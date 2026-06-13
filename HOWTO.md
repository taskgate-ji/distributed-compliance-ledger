# HOWTO: Using the DCL Docker Build

## Prerequisites

- Docker Engine installed and running
- The DCL repository cloned locally
- The pre-built Docker image `dcl-binary:latest` (see [PROCESS.md](./PROCESS.md) for how to build it)

---

## Quick Start

### 1. Verify the image exists

```bash
docker images dcl-binary
```

### 2. Run the dcld CLI

```bash
# See all available commands
docker run --rm dcl-binary /go/bin/dcld --help

# Check version
docker run --rm dcl-binary /go/bin/dcld version
```

### 3. Initialize a node (for local testing)

```bash
docker run --rm -v /tmp/dcl-data:/root/.dcl dcl-binary /go/bin/dcld init my-node --chain-id dcl-test
```

### 4. Create a key

```bash
docker run --rm -v /tmp/dcl-data:/root/.dcl dcl-binary /go/bin/dcld keys add my-key
```

### 5. Start the node

```bash
docker run -it --rm -v /tmp/dcl-data:/root/.dcl -p 26657:26657 -p 26656:26656 dcl-binary /go/bin/dcld start
```

---

## Extracting the Binary to the Host

If you want to use `dcld` directly on your host machine (not inside Docker):

```bash
# Extract the binary
docker run --rm -v $(pwd):/out dcl-binary cp /go/bin/dcld /out/dcld

# Make it executable (it already is, but just in case)
chmod +x ./dcld

# Verify
./dcld --help
```

The binary is ~81 MB and statically linked (CGO_ENABLED=0).

---

## Running as a Containerized Node

For a persistent node setup:

```bash
# Create a data directory
mkdir -p ~/dcl-data

# Initialize
docker run --rm -v ~/dcl-data:/root/.dcl dcl-binary /go/bin/dcld init my-node

# Start the node (exposes RPC and P2P ports)
docker run -d \
  --name dcl-node \
  -v ~/dcl-data:/root/.dcl \
  -p 26657:26657 \
  -p 26656:26656 \
  -p 1317:1317 \
  dcl-binary \
  /go/bin/dcld start
```

### Exposed Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 26656 | TCP | P2P (peer communication) |
| 26657 | TCP | RPC (Tendermint RPC) |
| 1317 | TCP | REST API (Cosmos SDK REST) |
| 26660 | TCP | Prometheus metrics |
| 8888 | TCP | gRPC-web |

---

## Custom Genesis Setup

```bash
# Initialize
docker run --rm -v ~/dcl-data:/root/.dcl dcl-binary /go/bin/dcld init my-node --chain-id dcl-chain

# Create genesis accounts
docker run --rm -v ~/dcl-data:/root/.dcl dcl-binary /go/bin/dcld add-genesis-account \
  $(docker run --rm -v ~/dcl-data:/root/.dcl dcl-binary /go/bin/dcld keys show my-key -a) \
  100000000stake

# Generate genesis transaction
docker run --rm -v ~/dcl-data:/root/.dcl dcl-binary /go/bin/dcld gentx my-key 100000000stake --chain-id dcl-chain

# Collect genesis transactions
docker run --rm -v ~/dcl-data:/root/.dcl dcl-binary /go/bin/dcld collect-gentxs
```

---

## Light Client

```bash
# Start a light client proxy
docker run --rm -v ~/dcl-data:/root/.dcl dcl-binary /go/bin/dcld light \
  --chain-id dcl-chain \
  --home /root/.dcl
```

---

## Running Queries

Once a node is running on localhost:26657:

```bash
# Query node status
docker run --rm dcl-binary /go/bin/dcld query status --node tcp://host.docker.internal:26657

# Query bank balances
docker run --rm dcl-binary /go/bin/dcld query bank balances \
  <address> \
  --node tcp://host.docker.internal:26657
```

---

## Building Again (Rebuild)

To rebuild the image from scratch (e.g. after pulling new code):

```bash
docker build --no-cache -t dcl-binary -f /tmp/Dockerfile-build-direct /path/to/distributed-compliance-ledger
```

Remove `--no-cache` for incremental builds (faster if only source files changed).

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `proxy.golang.org` timeout | Use the custom Dockerfile with `goproxy.cn` (see PROCESS.md) |
| `permission denied` on mounted volumes | Run with `--user $(id -u):$(id -g)` or fix permissions on the host dir |
| Port already in use | Change host port mapping: `-p 26658:26657` |
| Network issues inside container | Pass `--network host` to use the host's network stack |
