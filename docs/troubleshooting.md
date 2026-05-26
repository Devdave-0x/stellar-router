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
