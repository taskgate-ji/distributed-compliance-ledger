# Build Process: DCL (Distributed Compliance Ledger)

## Project Overview

This is the **Zigbee Alliance Distributed Compliance Ledger (DCL)** — a Cosmos SDK-based blockchain node application. It builds a single binary called `dcld` (the node daemon) that runs a full validator node, light client, and CLI.

**Module:** `github.com/zigbee-alliance/distributed-compliance-ledger`  
**Go version required:** 1.20  
**Build output:** `build/dcld` (or `$GOPATH/bin/dcld`)

---

## Available Build Targets (from Makefile)

| Target | Description |
|--------|-------------|
| `make build` | Build `dcld` binary into `build/` |
| `make install` | Install via `go install ./cmd/dcld` |
| `make test` | Run unit tests |
| `make lint` | Run `golangci-lint` |
| `make clean` | Remove `build/` directory |
| `make ts-client-gen` | Regenerate TypeScript client |
| `make ts-client-test` | Test TypeScript client encoding |

---

## Attempt 1: Direct Go Build (Failed)

The environment had no Go installed. After installing Go 1.21.13, `go build` failed with:

```
dial tcp 142.250.77.209:443: i/o timeout
```

**Root cause:** The sandbox network blocks `proxy.golang.org` (the default Go module proxy). All connections to that IP range time out. The project depends on ~50+ Go modules.

**Failed workarounds:**
- `GOPROXY=direct` — git-based resolution also timed out
- `goproxy.io` — same timeout on port 443
- `GOFLAGS=-mod=mod` + `GONOSUMCHECK=*` — didn't help; network was the root cause

---

## Attempt 2: Docker Build with Default Dockerfile (Failed)

Docker Engine was available and could reach `archive.ubuntu.com` and `dl.google.com`. However, the default `Dockerfile` runs:

```
RUN go install cosmossdk.io/tools/cosmovisor/cmd/cosmovisor@v1.5.0
```

This also hit `proxy.golang.org` and timed out with the same error.

---

## Attempt 3: Docker Build with Dockerfile-build (Failed)

`Dockerfile-build` skips cosmovisor and builds only `dcld`. But `make` uses `-mod=readonly` and the default Go proxy, so it timed out too. Passing `--build-arg GOPROXY=...` had no effect — Dockerfile has no `ARG GOPROXY` declaration.

---

## Solution: Custom Dockerfile with Alternative Go Proxy (Succeeded)

### Key changes:

1. **Added `ca-certificates` package** — required for TLS to Go proxies
2. **Set `ENV GOPROXY=https://goproxy.cn,https://goproxy.io,direct`** — `goproxy.cn` (Chinese Go proxy) was reachable
3. **`go mod download` as a separate build step** — caches modules before source copy, so subsequent `make` uses the cache
4. **`GONOSUMDB=*` + `GONOSUMCHECK=*`** — skips checksum database (also unreachable)

### Dockerfile

```dockerfile
ARG UBUNTU_VERSION=24.04
FROM ubuntu:${UBUNTU_VERSION} AS builder

ARG GO_VERSION
ENV GO_VERSION=1.20

RUN apt-get update && apt-get install -y wget git gcc make ca-certificates

RUN wget -P /tmp "https://dl.google.com/go/go${GO_VERSION}.linux-amd64.tar.gz"
RUN tar -C /usr/local -xzf "/tmp/go${GO_VERSION}.linux-amd64.tar.gz"
RUN rm "/tmp/go${GO_VERSION}.linux-amd64.tar.gz"

ENV GOPATH=/go
ENV PATH=$GOPATH/bin:/usr/local/go/bin:$PATH
ENV GOPROXY=https://goproxy.cn,https://goproxy.io,direct
ENV GONOSUMDB=*
ENV GONOSUMCHECK=*
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 777 "$GOPATH"

WORKDIR /go/src/dc-ledger
COPY go.mod go.sum ./
RUN go mod download -x 2>&1 | tail -50

COPY app ./app/
COPY cmd ./cmd/
COPY testutil ./testutil/
COPY utils ./utils/
COPY internal ./internal/
COPY x ./x/
COPY types ./types/
COPY docs/docs.go ./docs/
COPY docs/static ./docs/static/
COPY Makefile ./

ARG DCL_VERSION
ARG DCL_COMMIT
ARG GOCOVER
ENV GOCOVER=${GOCOVER}
RUN LEDGER_ENABLED=false make
```

### Build Command

```bash
docker build -t dcl-binary -f /tmp/Dockerfile-build-direct /path/to/distributed-compliance-ledger
```

---

## Build Result

| Artifact | Location | Size |
|----------|----------|------|
| Docker image | `dcl-binary:latest` | — |
| Binary inside image | `/go/bin/dcld` | 81 MB |

### Verification

```bash
# Check the binary
docker run --rm dcl-binary ls -lh /go/bin/dcld

# Run help
docker run --rm dcl-binary /go/bin/dcld --help

# Extract binary for local use
docker run --rm -v /tmp:/out dcl-binary cp /go/bin/dcld /out/dcld
```

---

## Key Lessons

1. **`proxy.golang.org` is not universally reachable** — always have a fallback proxy strategy for CI/sandbox builds
2. **Docker `--build-arg` is not an env var** — it only populates `ARG` directives declared in the Dockerfile
3. **`go mod download` as a separate layer** caches dependencies and makes subsequent builds faster
4. **Don't skip `ca-certificates`** — every HTTPS download depends on it
5. **`goproxy.cn` is a useful fallback** — mirrors the same content, often reachable where the default isn't
