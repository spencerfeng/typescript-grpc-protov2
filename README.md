# typescript-grpc-protov2

## Purpose

This repo demonstrates using the `verify` method from [protobuf.js](https://github.com/protobufjs/protobuf.js) with the **proto2** specification. Unlike proto3, proto2 allows the `required` field rule, and `verify` enforces that required fields are present — making it useful for strict message validation in gRPC services.

## How to Test with grpcurl

Make sure the server is running, then use the following commands.

**List methods:**
```bash
grpcurl -plaintext -import-path proto -import-path proto/vendor -proto hello.proto localhost:50051 list proto.Greeter
```

**Call SayHello:**
```bash
grpcurl -plaintext -import-path proto -import-path proto/vendor -proto hello.proto -d '{"firstName": "John", "lastName": "Doe"}' localhost:50051 proto.Greeter/SayHello
```

Install grpcurl if needed: `brew install grpcurl`

## Load Testing with ghz

[ghz](https://ghz.sh) is a gRPC benchmarking and load testing tool.

### Install ghz

```bash
brew install ghz
```

Or download a binary from the [ghz releases page](https://github.com/bojand/ghz/releases).

### Run a load test against `Greeter/SayHello`

```bash
ghz \
  --insecure \
  --import-paths proto,proto/vendor \
  --proto hello.proto \
  --call proto.Greeter/SayHello \
  --data '{"firstName": "John", "lastName": "Doe"}' \
  localhost:50051
```

### Common options

| Flag | Description |
|------|-------------|
| `--concurrency` / `-c` | Number of concurrent workers (default: 50) |
| `--requests` / `-n` | Total number of requests to send (default: 200) |
| `--duration` / `-z` | Duration of the test, e.g. `30s`, `1m` (overrides `--requests`) |
| `--rps` | Target requests per second (0 = unlimited) |
| `--timeout` / `-t` | Per-request timeout (default: `20s`) |

#### Example: 10 concurrent workers for 30 seconds at 100 RPS

```bash
ghz \
  --insecure \
  --import-paths proto,proto/vendor \
  --proto hello.proto \
  --call proto.Greeter/SayHello \
  --data '{"firstName": "John", "lastName": "Doe"}' \
  --concurrency 50 \
  --duration 30s \
  --rps 1000 \
  localhost:50051
```

### Output formats

ghz defaults to a summary printed to stdout. To save results in other formats:

```bash
# JSON
ghz ... --output results.json --format json

# HTML report
ghz ... --output report.html --format html
```
