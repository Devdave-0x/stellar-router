# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### On-Chain Contracts

#### router-core
- Central dispatcher for route resolution and registration
- Global and per-route pause controls
- Event emission on route resolution
- Support for versioned routing through router-registry

#### router-registry
- Versioned contract address registry with `(name, version)` keying
- Monotonic version enforcement
- Deprecation support with `get_latest` for non-deprecated entries
- Contract address versioning and migration support

#### router-access
- Three-tier role-based access control (RBAC)
  - Super admin: Full permissions
  - Role admin: Can grant/revoke specific named roles
  - Role members: Hold named roles
- Address blacklisting to prevent role grants
- Role enumeration and querying capabilities

#### router-middleware
- Pre/post call hooks for routing operations
- Per-route rate limiting with configurable time windows
- Global and per-route enable/disable toggles
- Call event logging and audit trails
- Circuit breaker protection for failing routes

#### router-timelock
- Delayed execution queue for sensitive router configuration changes
- Configurable minimum delay enforcement
- Operation cancellation before execution
- Event logging for all state changes

#### router-multicall
- Batch execution of multiple cross-contract calls in single transaction
- Required vs. optional call classification
- Batch failure handling with success/failure counts
- Public execute_batch interface (not admin-only)
- Configurable maximum batch size
