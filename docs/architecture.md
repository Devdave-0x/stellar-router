# Architecture

This document provides a comprehensive overview of the stellar-router system architecture, including the six on-chain contracts, off-chain components, and their interactions.

## System Overview

stellar-router is a modular, layered routing infrastructure for Soroban. Each component has a single responsibility and communicates through well-defined interfaces.

```mermaid
graph TB
    Client["Client Applications"]
    
    subgraph OnChain["On-Chain Contracts"]
        Core["router-core<br/>(Dispatcher)"]
        Registry["router-registry<br/>(Address Book)"]
        Access["router-access<br/>(RBAC)"]
        Middleware["router-middleware<br/>(Rate Limiting)"]
        Timelock["router-timelock<br/>(Delayed Exec)"]
        Multicall["router-multicall<br/>(Batching)"]
    end
    
    subgraph OffChain["Off-Chain Components"]
        API["api-server<br/>(Simulation & Status)"]
        Metrics["metrics-exporter<br/>(Prometheus)"]
    end
    
    subgraph External["External Services"]
        Soroban["Soroban RPC"]
        Prom["Prometheus"]
        Grafana["Grafana"]
    end
    
    Client -->|invoke| Core
    Client -->|simulate| API
    Client -->|subscribe| API
    
    Core -->|resolve| Registry
    Core -->|check perms| Access
    Core -->|route through| Middleware
    Middleware -->|delay| Timelock
    Multicall -->|batch calls| Core
    
    API -->|query state| Soroban
    Metrics -->|scrape| Soroban
    Metrics -->|export| Prom
    Prom -->|visualize| Grafana
    
    style Client fill:#fff,stroke:#333,stroke-width:2px
    style OnChain fill:#e1f5ff,stroke:#01579b,stroke-width:2px
    style OffChain fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    style External fill:#f1f8e9,stroke:#33691e,stroke-width:2px
```

## On-Chain Contract Architecture

### 1. router-core (Central Dispatcher)

**Purpose**: Entry point for all routing operations. Resolves route names to contract addresses.

**Key Responsibilities**:
- Maintains `name → (address, route_metadata)` mapping
- Handles route resolution with version support
- Enforces global and per-route pause controls
- Emits events on every resolution

**Interface**:
```rust
pub fn register_route(env: Env, caller: Address, name: Symbol, address: Address)
pub fn resolve_route(env: Env, name: Symbol) -> Address
pub fn pause_route(env: Env, caller: Address, name: Symbol, paused: bool)
pub fn set_global_pause(env: Env, caller: Address, paused: bool)
```

### 2. router-registry (Versioned Address Book)

**Purpose**: Maintain versioned contract addresses with deprecation support.

**Key Responsibilities**:
- Store multiple versions of a single contract address
- Enforce monotonic version numbering
- Support deprecation to mark old versions as inactive
- Provide `get_latest()` for non-deprecated entries

**Interface**:
```rust
pub fn register(env: Env, caller: Address, name: Symbol, address: Address, version: u32)
pub fn get(env: Env, name: Symbol, version: u32) -> Option<Address>
pub fn get_latest(env: Env, name: Symbol) -> Option<Address>
pub fn deprecate(env: Env, caller: Address, name: Symbol, version: u32)
```

### 3. router-access (Role-Based Access Control)

**Purpose**: Three-tier permission model for contract operations.

**Key Responsibilities**:
- Manage super admin, role admins, and role members
- Enforce role-based authorization checks
- Support address blacklisting
- Emit auth events

**Tiers**:
- **Super Admin**: Can transfer admin, grant/revoke all roles, blacklist addresses
- **Role Admin**: Can grant/revoke a specific named role
- **Role Member**: Holds a named role, can act on behalf of that role

**Interface**:
```rust
pub fn transfer_super_admin(env: Env, caller: Address, new_admin: Address)
pub fn grant_role(env: Env, caller: Address, role: Symbol, member: Address)
pub fn revoke_role(env: Env, caller: Address, role: Symbol, member: Address)
pub fn has_role(env: Env, address: Address, role: Symbol) -> bool
pub fn blacklist(env: Env, caller: Address, address: Address, blacklisted: bool)
```

### 4. router-middleware (Rate Limiting & Logging)

**Purpose**: Pre/post call hooks for operations on routes.

**Key Responsibilities**:
- Enforce per-route rate limits
- Support global and per-route enable/disable
- Log all call events for audit trails
- Implement circuit breaker for failure isolation

**Interface**:
```rust
pub fn set_rate_limit(env: Env, caller: Address, route: Symbol, max_calls: u32, window_secs: u32)
pub fn check_rate_limit(env: Env, caller: Address, route: Symbol) -> bool
pub fn pre_call(env: Env, route: Symbol, caller: Address) -> bool
pub fn post_call(env: Env, route: Symbol, caller: Address, success: bool)
pub fn enable_route(env: Env, caller: Address, route: Symbol, enabled: bool)
```

### 5. router-timelock (Delayed Execution)

**Purpose**: Queue sensitive configuration changes with a minimum delay.

**Key Responsibilities**:
- Store pending operations with execution delay
- Enforce minimum wait time before execution
- Support operation cancellation
- Emit timeline events

**Interface**:
```rust
pub fn queue_operation(env: Env, caller: Address, operation: Bytes, delay_secs: u32) -> u64
pub fn execute_operation(env: Env, caller: Address, op_id: u64)
pub fn cancel_operation(env: Env, caller: Address, op_id: u64)
pub fn get_operation(env: Env, op_id: u64) -> Operation
```

### 6. router-multicall (Batch Execution)

**Purpose**: Execute multiple cross-contract calls in a single transaction.

**Key Responsibilities**:
- Accept batches of calls (required vs. optional)
- Execute calls in sequence
- Report success/failure per call
- Support configurable batch size limits

**Interface**:
```rust
pub fn execute_batch(env: Env, caller: Address, calls: Vec<Call>) -> BatchResult
pub fn set_max_batch_size(env: Env, caller: Address, max_size: u32)
pub fn get_max_batch_size(env: Env) -> u32
```

## Contract Interaction Flows

### Route Resolution Flow

```mermaid
sequenceDiagram
    Client->>Core: resolve_route("swap_route")
    Core->>Access: has_role(caller, "router_user")
    Access-->>Core: true/false
    alt Access Denied
        Core-->>Client: error
    else Access Granted
        Core->>Middleware: pre_call("swap_route", caller)
        Middleware-->>Core: allowed/rate_limited
        alt Rate Limited
            Core-->>Client: error
        else Allowed
            Core->>Registry: get_latest("swap_route")
            Registry-->>Core: contract_address
            Core->>Middleware: post_call("swap_route", caller, success)
            Core-->>Client: contract_address
        end
    end
```

### Sensitive Operation Flow (with Timelock)

```mermaid
sequenceDiagram
    Admin->>Timelock: queue_operation("upgrade_contract", delay=86400)
    Timelock-->>Admin: op_id=42
    Note over Timelock: Stores operation, waits 24h
    Admin->>Timelock: execute_operation(op_id=42)
    alt Before delay elapsed
        Timelock-->>Admin: error (too early)
    else Delay elapsed
        Timelock->>Core: invoke queued_operation
        Core-->>Timelock: success
        Timelock-->>Admin: executed
    end
```

### Batch Call Flow

```mermaid
sequenceDiagram
    Client->>Multicall: execute_batch([call1(required), call2(optional), call3(required)])
    loop For each call
        Multicall->>Target: invoke_call
        Target-->>Multicall: result
        alt Call failed & required
            Multicall-->>Client: error (batch aborted)
            break Abort batch
        end
    end
    Multicall-->>Client: BatchResult {success: 2, failed: 1}
```

## Data Flow: A Complete Route Resolution

When a client requests route resolution:

1. **Authentication (router-access)**
   - Client signs transaction with their keypair
   - router-access verifies the caller has required role
   
2. **Pre-call Hook (router-middleware)**
   - Rate limit check: has caller exceeded limits for this route?
   - Circuit breaker check: is this route failing?
   - Call logging: record the attempt
   
3. **Resolution (router-registry)**
   - Look up latest non-deprecated version of the route
   - Return contract address
   
4. **Response**
   - Return address to client
   - Emit event with resolution metadata

