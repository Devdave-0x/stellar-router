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

## Off-Chain Components

### router-api-server

**Purpose**: Provide developers with transaction simulation and real-time tracking.

**Architecture**:
- Accepts HTTP POST requests with contract invocation details
- Simulates transactions using Soroban RPC simulation endpoint
- WebSocket server for real-time transaction status updates
- Maintains in-memory cache of recent transactions

**Key Endpoints**:
```
POST /simulate    - Preview transaction outcome
GET  /health      - Health check
WS   /ws          - Transaction status feed
```

**Data Flow**:
```mermaid
graph LR
    Dev["Developer Client"]
    API["api-server"]
    RPC["Soroban RPC"]
    Cache["Transaction Cache"]
    
    Dev -->|POST /simulate| API
    API -->|sim/invoke| RPC
    RPC -->|result| API
    API -->|cache| Cache
    API -->|response| Dev
    
    Dev -->|WS /ws| API
    Cache -->|status update| Dev
```

### router-metrics-exporter

**Purpose**: Export contract metrics in Prometheus format for monitoring and alerting.

**Architecture**:
- Polls Soroban RPC at configurable intervals (default 15s)
- Reads contract state variables for each deployed router contract
- Exposes `/metrics` endpoint in Prometheus text format
- Runs as standalone service, can be containerized

**Metrics Categories**:
- **Contract State**: `router_*_total`, `router_*_paused`, `router_*_circuit_open`
- **Health**: `router_up`, `router_scrape_errors_total`, `router_scrape_duration_seconds`
- **Performance**: Histograms for scrape latency, counters for errors

**Data Flow**:
```mermaid
graph LR
    Contracts["Router Contracts<br/>(on-chain)"]
    RPC["Soroban RPC"]
    Exporter["metrics-exporter<br/>(poll loop)"]
    Prometheus["Prometheus"]
    Grafana["Grafana"]
    Alertmanager["Alertmanager"]
    
    Exporter -->|query state| RPC
    RPC -->|contract data| Exporter
    Exporter -->|/metrics| Prometheus
    Prometheus -->|evaluate rules| Prometheus
    Prometheus -->|alert| Alertmanager
    Prometheus -->|scrape| Grafana
    Grafana -->|visualize| Dashboard["On-Call Dashboard"]
```

## Deployment Architecture

### Local Development

```mermaid
graph TB
    subgraph "Developer Machine"
        VSCode["VS Code"]
        Docker["Docker Desktop"]
    end
    
    subgraph "Docker Compose Stack"
        Soroban["Stellar Testnet<br/>(via SDK)"]
        Contracts["Router Contracts"]
        API["api-server:8080"]
        Metrics["metrics-exporter:9090"]
        Prometheus["Prometheus:9090"]
        Grafana["Grafana:3000"]
    end
    
    VSCode -->|build/test| Docker
    Docker -->|deploy| Contracts
    API -->|query| Soroban
    Metrics -->|scrape| Soroban
    Prometheus -->|scrape| Metrics
    Grafana -->|query| Prometheus
```

### Production Deployment

```mermaid
graph TB
    subgraph "Load Balancer"
        LB["nginx/HAProxy"]
    end
    
    subgraph "API Tier"
        API1["api-server:1"]
        API2["api-server:2"]
        API3["api-server:3"]
    end
    
    subgraph "Monitoring Tier"
        Metrics["metrics-exporter"]
    end
    
    subgraph "Prometheus Stack"
        Prom["Prometheus"]
        AM["Alertmanager"]
    end
    
    subgraph "Observability"
        Grafana["Grafana"]
        Loki["Loki (optional)"]
    end
    
    subgraph "Stellar Mainnet"
        Contracts["Router Contracts"]
        RPC["Soroban RPC"]
    end
    
    Client["Clients"]
    Client -->|/simulate| LB
    LB -->|route| API1
    LB -->|route| API2
    LB -->|route| API3
    
    API1 -->|query| RPC
    Metrics -->|poll| RPC
    Metrics -->|export| Prom
    Prom -->|rules| AM
    Prom -->|query| Grafana
    AM -->|alert| OpsTeam["Ops Team"]
```

## Key Design Decisions

### 1. Layered Responsibility

Each contract handles exactly one concern:
- **Core**: Routing dispatch
- **Registry**: Address versioning
- **Access**: Authorization
- **Middleware**: Pre/post processing
- **Timelock**: Delayed execution
- **Multicall**: Batch processing

**Benefit**: Contracts stay small, testable, and upgradeable independently.

### 2. Off-Chain Separation

Monitoring and simulation are off-chain because:
- Soroban contracts cannot open network sockets
- Off-chain components don't hold keys (read-only or fire-and-forget)
- Easier to update off-chain logic without contract upgrade

**Benefit**: Operational flexibility and separation of concerns.

### 3. Backward Compatibility via Versioning

router-registry supports multiple versions of each contract address:
- Deploying a new contract doesn't invalidate the route
- Old versions can be deprecated gradually
- `get_latest()` returns newest active version

**Benefit**: Zero-downtime deployments and graceful migration paths.

### 4. Circuit Breaker Pattern

router-middleware tracks consecutive failures per route:
- If failures exceed threshold, route is circuit-open
- Prevents cascading failures into dependent systems
- Manual reset required (prevents silent recovery issues)

**Benefit**: Fault isolation and faster incident detection.

### 5. Admin Key Protection via Timelock

Sensitive operations (contract upgrades, role changes) go through router-timelock:
- Requires minimum delay (typically 24h)
- Can be cancelled during delay window
- Provides audit trail

**Benefit**: Detects and mitigates admin key compromise.

## State Management & Contract Communication

### Persistent Storage Strategy

Each contract uses Soroban persistent storage for state:

```rust
// State is stored with explicit persistence keys
env.storage().persistent()
    .set(&DataKey::RouteMap(route_name), &route_data)
```

**State Ownership**:
- **router-core**: Routes and global pause flag
- **router-registry**: Versioned addresses and deprecation status
- **router-access**: Roles, admins, blacklists
- **router-middleware**: Rate limit counters, circuit breaker state
- **router-timelock**: Pending operations and execution timeline
- **router-multicall**: Batch configuration (max size limits only, not call history)

### Cross-Contract Invocation Pattern

Contracts communicate through Soroban's native cross-contract call mechanism:

```rust
// In router-core
let registry_result = env.invoke_contract::<Address>(
    &registry_address,
    &Symbol::new(&env, "get_latest"),
    &args
);
```

**Call Direction**:
```
router-core
  ├─→ router-registry (get_latest)
  ├─→ router-access (has_role)
  └─→ router-middleware (pre_call, post_call)

router-middleware
  ├─→ router-timelock (check_pending_delay)
  └─→ router-multicall (execute_batch)
```

### Event Emission

All state changes emit events for off-chain indexing:

```rust
// Example: RouteResolved event
env.events().publish(
    (Symbol::new(&env, "route_resolved"), route_name),
    (caller, resolved_address, timestamp)
);
```

**Event Types**:
- **RouteResolved**: `(route, caller, address, timestamp)`
- **CircuitOpened**: `(route, failure_count, timestamp)`
- **AdminTransferred**: `(old_admin, new_admin, timestamp)`
- **OperationQueued**: `(operation_id, delay_secs, timestamp)`

## API Contracts & Type Definitions

### Common Types

```rust
// Generic error type
pub enum Error {
    Unauthorized,
    RateLimited,
    CircuitOpen,
    NotFound,
    AlreadyExists,
    InvalidInput,
}

// Route metadata
pub struct Route {
    pub name: Symbol,
    pub address: Address,
    pub version: u32,
    pub enabled: bool,
    pub paused: bool,
}

// Batch call definition
pub struct Call {
    pub contract: Address,
    pub function: Symbol,
    pub args: Vec<Value>,
    pub required: bool,  // true = fail batch, false = skip
}

// Batch result
pub struct BatchResult {
    pub success_count: u32,
    pub failed_count: u32,
    pub results: Vec<CallResult>,
}
```

## Performance Considerations

### Contract Execution

- **router-core resolution**: ~500ms (includes RPC latency)
- **Rate limit check**: ~50ms per-route state read
- **RBAC validation**: ~100ms with role lookup

### Off-Chain Components

- **Metrics exporter scrape**: ~2-5s for all six contracts
- **API server simulation**: ~500ms-1s per transaction
- **WebSocket broadcast**: <10ms per update

### Optimization Strategies

1. **Contract State Caching**: Off-chain components cache contract state between scrapes
2. **Lazy Role Loading**: router-access loads roles on-demand
3. **Event Batching**: Multiple route changes emit single batch event
4. **Circuit Breaker Caching**: Middleware caches breaker state locally for 1-minute windows

## Testing Architecture

### Unit Tests

Each contract has isolated unit tests with mock storage and events:
- 8 tests for router-core
- 7 tests for router-access
- 6+ tests per other contracts

### Integration Tests

Cross-contract tests verify interactions:
- Route resolution with versioning
- Authorization enforcement across contracts
- Timelock execution and cancellation

### Load Testing

Artillery-based load tests for:
- Concurrent route resolutions
- Rate limit enforcement under load
- Metrics exporter scrape performance

See `integration-tests/` and `scripts/load-test.sh` for details.

## Security Considerations

### Threat Model

- **Trust Boundary**: Admin keypair (protected via multi-sig recommended)
- **Off-Chain**: Read-only or fire-and-forget (no signing keys held)
- **On-Chain**: All mutations require admin or role authorization

### Attack Vectors & Mitigations

| Threat | Impact | Mitigation |
|--------|--------|-----------|
| Admin key compromise | Attacker can register malicious routes | Use multi-sig, rotate keys via timelock |
| Route resolution hijacking | Attacker redirects traffic to malicious contract | RBAC + circuit breaker + event monitoring |
| Rate limit bypass | DDoS vector | Per-route rate limits + global pause |
| Replay attacks | Resend old transactions | Soroban sequence numbers + nonce middleware |
| Storage exhaustion | DoS via large batches | `max_batch_size` limit + storage fees |

For complete security guidance, see [docs/security.md](security.md).

## Monitoring & Observability

### Key Metrics to Monitor

```
# Circuit breaker health
router_middleware_circuit_open == 0

# Route availability
rate(router_core_total_routed[5m]) > 0

# Error rate
router_middleware_failure_count < 3

# Scraper health
router_up == 1

# Rate limit pressure
router_middleware_rate_limit_hits > 0
```

### Alerting Rules

See [metrics/alerts.yml](../metrics/alerts.yml) for 15 pre-configured alerting rules covering:
- Circuit breaker trips
- High error rates
- Rate limit violations
- Exporter health issues

## References

- **Soroban Docs**: https://developers.stellar.org/docs/learn/concepts/soroban-overview
- **Security Guide**: [docs/security.md](security.md)
- **Plugin System**: [docs/plugin-system.md](plugin-system.md)
- **Metrics Setup**: [metrics/README.md](../metrics/README.md)
- **Integration Tests**: [integration-tests/README.md](../integration-tests/tests/README.md)
- **Keep a Changelog**: https://keepachangelog.com/



