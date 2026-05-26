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

---

## Authentication and Authorization Failures

### Problem: "Unauthorized - caller does not have required role"

**Symptoms**:
- Transactions fail with `Unauthorized` error
- Admin operations fail even with correct keypair
- Logs show `has_role(address, "router_admin") = false`

**Root Causes**:
1. Admin role was not granted to your account
2. Using wrong keypair (different from one that deployed contracts)
3. Account is blacklisted
4. Role name is misspelled (case-sensitive)

**Resolution**:

```bash
# 1. Check if your account has the required role
stellar contract invoke \
  --id $ROUTER_ACCESS_CONTRACT_ID \
  --network testnet \
  -- has_role \
  --address $YOUR_ACCOUNT \
  --role "router_admin"
# Expected: true

# 2. Check if your account is blacklisted
stellar contract invoke \
  --id $ROUTER_ACCESS_CONTRACT_ID \
  --network testnet \
  -- is_blacklisted \
  --address $YOUR_ACCOUNT
# Expected: false

# 3. Grant the role (if you're super admin)
stellar contract invoke \
  --id $ROUTER_ACCESS_CONTRACT_ID \
  --network testnet \
  -- grant_role \
  --caller $SUPER_ADMIN_ACCOUNT \
  --role "router_admin" \
  --member $YOUR_ACCOUNT

# 4. Verify role was granted
stellar contract invoke \
  --id $ROUTER_ACCESS_CONTRACT_ID \
  --network testnet \
  -- has_role \
  --address $YOUR_ACCOUNT \
  --role "router_admin"
```

### Problem: "Rate limit exceeded"

**Symptoms**:
- Route operations fail with `RateLimited` error
- Logs show `Rate limit exceeded: 100 calls per 60s`
- Sudden failures after many requests

**Root Causes**:
1. Account exceeded per-route rate limit
2. Global router is rate-limited
3. Rate limit window hasn't reset

**Resolution**:

```bash
# 1. Check current rate limit for a route
stellar contract invoke \
  --id $ROUTER_MIDDLEWARE_CONTRACT_ID \
  --network testnet \
  -- get_rate_limit \
  --route "my-route"

# 2. Wait for rate limit window to reset
# Windows are typically 60 seconds
sleep 60

# 3. Increase rate limit (if you're admin)
stellar contract invoke \
  --id $ROUTER_MIDDLEWARE_CONTRACT_ID \
  --network testnet \
  -- set_rate_limit \
  --caller $ADMIN_ACCOUNT \
  --route "my-route" \
  --max_calls 500 \
  --window_secs 60

# 4. For development/testing, disable rate limiting
stellar contract invoke \
  --id $ROUTER_MIDDLEWARE_CONTRACT_ID \
  --network testnet \
  -- enable_route \
  --caller $ADMIN_ACCOUNT \
  --route "my-route" \
  --enabled false
# Then re-enable when done testing
```

### Problem: "Circuit breaker open - route unavailable"

**Symptoms**:
- Route operations fail with `CircuitOpen` error
- Logs show `Circuit breaker is open for route: my-route`
- Route was working but suddenly fails

**Root Causes**:
1. Route target contract is failing consistently
2. Target contract is deployed but has bugs
3. Target contract address is incorrect

**Resolution**:

```bash
# 1. Check circuit breaker status
stellar contract invoke \
  --id $ROUTER_MIDDLEWARE_CONTRACT_ID \
  --network testnet \
  -- get_circuit_status \
  --route "my-route"

# 2. Verify target contract exists and is healthy
stellar contract info --id $TARGET_CONTRACT_ID

# 3. Test target contract directly
stellar contract invoke \
  --id $TARGET_CONTRACT_ID \
  --network testnet \
  -- your_function_name

# 4. If target contract has bugs, fix and redeploy:
# - Deploy new version of target contract
# - Register new address in router-registry
# - Create new route version or update existing route

# 5. Manual circuit breaker reset (if admin)
# Note: stellar-router uses manual reset (doesn't auto-recover)
# This is by design to prevent silent failures
stellar contract invoke \
  --id $ROUTER_MIDDLEWARE_CONTRACT_ID \
  --network testnet \
  -- reset_circuit \
  --caller $ADMIN_ACCOUNT \
  --route "my-route"
```

---

## Docker and Deployment Issues

### Problem: "Docker container exits immediately"

**Symptoms**:
- Container starts then immediately stops
- `docker logs container_name` shows error but no traceback
- Dockerfile build succeeds but run fails

**Root Causes**:
1. Environment variables not set inside container
2. RPC endpoint unreachable from container network
3. Port is already in use on host
4. Permissions issue writing to volume mounts

**Resolution**:

```bash
# 1. Check container logs for detailed error
docker logs container_name
docker logs --tail 50 container_name  # Last 50 lines

# 2. Verify environment variables are set in docker-compose.yml
# or passed via -e flag
docker run -e SOROBAN_RPC_URL="https://soroban-testnet.stellar.org" \
           -e ROUTER_CORE_CONTRACT_ID="C..." \
           stellar-router:latest

# 3. Check if RPC endpoint is reachable from container
docker run --rm \
  stellar-router:latest \
  curl -I https://soroban-testnet.stellar.org/

# 4. Verify port is not in use on host
netstat -tuln | grep 9090  # metrics-exporter
netstat -tuln | grep 8080  # api-server

# 5. If port is in use, either:
# a) Kill the process on that port
# b) Change port mapping in docker-compose.yml
```

### Problem: "Docker Compose network connectivity issues"

**Symptoms**:
- api-server can't reach Prometheus
- metrics-exporter can't reach Soroban RPC
- `docker-compose logs` shows connection refused

**Root Causes**:
1. Service names are incorrect in configuration
2. Services haven't fully started yet
3. Network is not created properly

**Resolution**:

```bash
# 1. Verify all services are running
docker-compose ps
# Should show all services with "Up" status

# 2. Check service names match docker-compose.yml
# Services communicate via <service_name>:<port>
docker-compose exec api-server \
  curl http://prometheus:9090/health

# 3. Wait for services to be healthy
docker-compose up --wait
# Or manually wait
sleep 10

# 4. Check Docker network
docker network ls
docker network inspect stellar-router_default

# 5. Rebuild and restart if needed
docker-compose down
docker-compose build
docker-compose up
```

### Problem: "Grafana dashboard is empty / no metrics"

**Symptoms**:
- Grafana loads but shows no data
- "No data" in all dashboard panels
- Prometheus scrape target shows "DOWN"

**Root Causes**:
1. metrics-exporter is not running or crashed
2. Prometheus scrape configuration is incorrect
3. Prometheus → exporter network connectivity issue
4. Contract state is empty (no metrics to export)

**Resolution**:

```bash
# 1. Verify metrics-exporter is running
docker-compose ps router-metrics-exporter
# Should show "Up"

# 2. Check metrics-exporter logs
docker-compose logs router-metrics-exporter

# 3. Verify metrics endpoint is working
curl http://localhost:9090/metrics
# Should return Prometheus-format metrics

# 4. Check Prometheus scrape target
# Visit http://localhost:9090 (Prometheus)
# Go to Status → Targets
# Should show "router-metrics-exporter" as "UP"

# 5. Verify Prometheus can reach exporter
docker-compose exec prometheus \
  curl http://router-metrics-exporter:9090/metrics

# 6. Check contracts are deployed and initialized
# Empty contracts produce no metrics
docker-compose exec router-metrics-exporter /bin/bash
curl http://$SOROBAN_RPC_URL -X POST \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"getLedgerEntries","params":[{"keys":["..."]}]}'
```

### Problem: "Permission denied when writing to Docker volume"

**Symptoms**:
- Container fails with `Permission denied` writing to `/var/log`
- Volume mounts work on development machine but fail in CI/CD
- Error: `failed to open file: permission denied`

**Root Causes**:
1. Container is running as non-root but volume owned by root
2. File permissions don't match container user
3. SELinux or AppArmor restrictions

**Resolution**:

```bash
# 1. Check volume ownership on host
ls -la /path/to/volume

# 2. Ensure volume directory is writable
chmod 755 /path/to/volume

# 3. In Dockerfile, create non-root user with correct permissions
# Example:
RUN useradd -m -u 1000 appuser && \
    chown -R appuser:appuser /app
USER appuser

# 4. Or adjust docker-compose.yml volume permissions
volumes:
  - ./logs:/app/logs:rw  # Ensure :rw (read-write)

# 5. For CI/CD, ensure volume directory exists before running container
mkdir -p ./logs
chmod 777 ./logs  # CI/CD might run as different user
```

---

## General Debugging Tips

### Enable Debug Logging

```bash
# Set log level to DEBUG
export RUST_LOG=debug
cargo run -p metrics

# Or with docker-compose
environment:
  - RUST_LOG=debug
```

### Inspect Contract State Directly

```bash
# Query contract storage
stellar contract invoke \
  --id $CONTRACT_ID \
  --network testnet \
  -- get_admin

# List all stored keys
soroban contract inspect --id $CONTRACT_ID
```

### Check Transaction History

```bash
# View failed transactions
curl "https://horizon-testnet.stellar.org/accounts/$ACCOUNT_ID/transactions?order=desc&limit=10"

# Get detailed transaction info
curl "https://horizon-testnet.stellar.org/transactions/$TX_HASH"
```

---

## Getting Help

If you're still stuck:

1. **Check the logs**: Always run with `RUST_LOG=debug` for detailed output
2. **Review the architecture**: See [docs/architecture.md](architecture.md)
3. **Security guide**: See [docs/security.md](security.md)
4. **GitHub issues**: Search for similar issues or create a new one
5. **Community**: Join the Stellar developer community on Discord

See [README.md](../README.md) for links to documentation and community resources.

