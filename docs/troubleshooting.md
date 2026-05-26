# Troubleshooting Guide

This guide covers common setup and runtime issues developers and integrators encounter with stellar-router. For each issue, we provide the root cause and resolution steps.

## RPC Connection Errors

### Problem: "Failed to connect to RPC endpoint"

**Symptoms**:
- api-server crashes on startup with `ConnectionRefused`
- metrics-exporter fails to scrape contract state
- Logs show `Failed to connect to https://soroban-testnet.stellar.org`

**Root Causes**:
1. Incorrect RPC URL environment variable
2. RPC endpoint is down or unreachable
3. Network firewall blocking outbound connections
4. Incorrect network passphrase (for transaction building)

**Resolution**:

```bash
# 1. Verify RPC endpoint is reachable
curl -I https://soroban-testnet.stellar.org/

# 2. Check environment variables
echo $SOROBAN_RPC_URL
# Expected: https://soroban-testnet.stellar.org (testnet)
#           https://rpc-mainnet.stellar.org (mainnet - if available)

# 3. For api-server, set explicitly
export SOROBAN_RPC_URL="https://soroban-testnet.stellar.org"
cargo run -p api-server

# 4. For metrics-exporter
export ROUTER_RPC_URL="https://soroban-testnet.stellar.org"
cargo run -p router-metrics-exporter

# 5. Test connection with curl
curl https://soroban-testnet.stellar.org/health
# Should return 200 OK
```

### Problem: "RPC timeout during contract simulation"

**Symptoms**:
- api-server `/simulate` endpoint returns 504 Gateway Timeout
- metrics-exporter scrape hangs for 10+ seconds
- Logs show `Request timeout after 10s`

**Root Causes**:
1. RPC endpoint is slow or overloaded
2. RPC timeout is set too low
3. Network latency is high (geographic distance)

**Resolution**:

```bash
# 1. Increase RPC timeout (default 10s)
export ROUTER_RPC_TIMEOUT_SECS=30
cargo run -p router-metrics-exporter

# 2. Check RPC endpoint status and load
curl https://soroban-testnet.stellar.org/health | jq

# 3. If consistently slow, try alternative RPC endpoint (if available)
# Stellar provides multiple RPC endpoints for redundancy

# 4. For production, implement RPC endpoint health checks
# and fallback to secondary RPC if primary is slow
```

### Problem: "Network passphrase mismatch"

**Symptoms**:
- Contract invocation fails with `XdrError("Invalid network passphrase")`
- Simulation succeeds but invocation fails

**Root Causes**:
- Using testnet RPC but mainnet passphrase
- Hardcoded passphrase doesn't match deployment network

**Resolution**:

```bash
# Testnet passphrase (default)
export STELLAR_NETWORK_PASSPHRASE="Test SDF Network ; September 2015"

# Mainnet passphrase
export STELLAR_NETWORK_PASSPHRASE="Public Global Stellar Network ; September 2015"

# Verify which network RPC is on
curl https://soroban-testnet.stellar.org/health | jq '.network'

# In your code, ensure passphrase matches RPC network
```

---

## Contract Not Initialized or Found

### Problem: "Contract not found"

**Symptoms**:
- api-server returns `ContractNotFound` error
- metrics-exporter fails with `Contract does not exist`
- Logs show contract address is null or invalid

**Root Causes**:
1. Contract ID is incorrect or not yet deployed
2. Contract was deployed to wrong network
3. Environment variable `ROUTER_*_CONTRACT_ID` is not set

**Resolution**:

```bash
# 1. Verify contract is deployed
export SOROBAN_RPC_URL="https://soroban-testnet.stellar.org"
stellar contract info --id CAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAABSC4

# 2. Check environment variables are set
echo "Core: $ROUTER_CORE_CONTRACT_ID"
echo "Registry: $ROUTER_REGISTRY_CONTRACT_ID"
echo "Middleware: $ROUTER_MIDDLEWARE_CONTRACT_ID"
echo "Access: $ROUTER_ACCESS_CONTRACT_ID"
echo "Timelock: $ROUTER_TIMELOCK_CONTRACT_ID"
echo "Multicall: $ROUTER_MULTICALL_CONTRACT_ID"

# 3. Deploy contracts if not found
cd contracts && for dir in router-*/; do
    cd "$dir"
    stellar contract build
    stellar contract deploy --network testnet
    cd ..
done

# 4. Set environment variables from deployment output
export ROUTER_CORE_CONTRACT_ID="C..."
# ... repeat for all contracts
```

### Problem: "Contract state is empty or uninitialized"

**Symptoms**:
- Route lookups return null/empty results
- "Admin not set" or "Contract not initialized" errors
- All operations fail with `UnauthorizedError`

**Root Causes**:
1. Contract deployed but `initialize()` was never called
2. Admin keypair was not set after deployment
3. Initial routes/roles were not registered

**Resolution**:

```bash
# 1. Initialize the router-core contract
stellar contract invoke \
  --id $ROUTER_CORE_CONTRACT_ID \
  --network testnet \
  -- initialize \
  --admin $ADMIN_ACCOUNT

# 2. Set admin for router-access
stellar contract invoke \
  --id $ROUTER_ACCESS_CONTRACT_ID \
  --network testnet \
  -- transfer_super_admin \
  --caller $ADMIN_ACCOUNT \
  --new_admin $ADMIN_ACCOUNT

# 3. Register an initial route
stellar contract invoke \
  --id $ROUTER_REGISTRY_CONTRACT_ID \
  --network testnet \
  -- register \
  --caller $ADMIN_ACCOUNT \
  --name "my-first-route" \
  --address $TARGET_CONTRACT_ID \
  --version 1

# 4. Verify state
stellar contract invoke \
  --id $ROUTER_REGISTRY_CONTRACT_ID \
  --network testnet \
  -- get_latest \
  --name "my-first-route"
```
