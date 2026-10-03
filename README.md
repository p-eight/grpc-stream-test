# gRPC C++ Callback Client Practice

This project is a small lab for implementing and measuring a C++20 gRPC client with the callback API against a Python server. The server will provide deterministic controls for latency, CPU-heavy work, deadlines, cancellation, and injected failures so each client RPC shape can be exercised under load.

`minikv.proto` models an in-memory key-value service with every gRPC interaction shape:

| RPC | Shape | Purpose |
| --- | --- | --- |
| `Put`, `Get` | Unary | Basic request/response and deadline behavior |
| `Watch` | Server streaming | Snapshot and live prefix-matched updates |
| `BulkPut` | Client streaming | Batched writes and final acceptance summary |
| `Session` | Bidirectional streaming | Correlated commands plus unsolicited tracked-key events |

## Status

The API, generated Python bindings, vcpkg manifest, and C++ build are present. The C++ executable is still a placeholder; the callback client, Python server, tests, and benchmark runner remain to be implemented.

## Prerequisites

- CMake 3.24 or newer and Ninja
- A C++20 compiler (`clang++` or `g++`)
- A vcpkg checkout identified by `VCPKG_ROOT`
- Python 3.12 with `grpcio>=1.84.0` and `grpcio-tools` to regenerate Python bindings

The CMake configure step uses vcpkg manifest mode to install `fmt`, `grpc`, `protobuf`, and `quill` from `vcpkg.json`. The default platform triplet links those libraries statically; it does not attempt to make libc or other system runtimes static.

## Build

On Linux, configure a Release build with Clang:

```sh
export VCPKG_ROOT=/path/to/vcpkg
cmake -S . -B build -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DGRPC_STREAM_COMPILER=clang
cmake --build build --target grpc-stream-client
./out/cpp/grpc-stream-client
```

On Linux, use `-DGRPC_STREAM_COMPILER=gcc` for GCC. On other platforms, omit `GRPC_STREAM_COMPILER` to use the platform default, or use the standard `-DCMAKE_CXX_COMPILER=<path>` with an ABI-compatible `VCPKG_TARGET_TRIPLET`. Always use a fresh build directory when changing compilers or triplets.

The first configure compiles missing vcpkg dependencies and can take a long time. Under WSL, placing the build directory on the Linux filesystem avoids mounted-filesystem overhead while the executable still lands in this repository:

```sh
cmake -S "$PWD" -B "$HOME/build/grpc-stream-test" -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DGRPC_STREAM_COMPILER=clang
cmake --build "$HOME/build/grpc-stream-test" --target grpc-stream-client
```

CMake regenerates the C++ protobuf and gRPC sources under `<build>/generated/` whenever `minikv.proto` changes.

## Python Bindings

Create the Python environment from the pinned requirements:

```sh
python3.12 -m venv .venv
./.venv/bin/python -m pip install -r requirements.txt
```

Regenerate the checked-out Python bindings after changing the proto:

```sh
./.venv/bin/python -m grpc_tools.protoc \
  -I. \
  --python_out=out/python \
  --grpc_python_out=out/python \
  minikv.proto

PYTHONPATH=out/python ./.venv/bin/python -c \
  "import minikv_pb2, minikv_pb2_grpc"
```

## Planned Behavior

The C++ client will use unary completion callbacks and `ClientReadReactor`, `ClientWriteReactor`, and `ClientBidiReactor`; it will not use synchronous stubs or a manually polled completion queue. Scenarios will cover normal operation, explicit deadlines, `TryCancel()`, bounded concurrency, and all final gRPC statuses.

The Python server will preserve normal MiniKV behavior while independently controlling:

- Sleep-based response delay
- CPU-heavy work
- Non-OK gRPC status injection
- Application-level `SessionReply.error` responses

Scenario decisions must be reproducible from a seed and stable operation ID rather than a shared random-number generator whose order changes under concurrency.

## Performance Measurement

Run the server as a separate loopback process and build the client in Release mode. Warm up before collecting samples and measure RPC shapes separately before mixed workloads.

Record these inputs with every run: payload size, concurrency or offered load, in-flight limit, stream length, deadline, Python worker count, delay/CPU settings, error rate, and random seed.

Measure logical-operation latency with `std::chrono::steady_clock` from submission through the completion callback or `OnDone`. At a fixed offered load, include queue delay or scheduled-arrival-to-completion latency to avoid coordinated omission. Report:

- Throughput in operations/s, messages/s, and bytes/s
- Latency p50, p95, p99, and maximum
- Final gRPC status counts, cancellation attempts, and deadline totals
- Whole-stream latency and per-message rate for finite streams
- Time to first event, correlated delivery latency, and steady-state rate for `Watch`

Use fixed load or fixed concurrency and compare every scenario with fault injection and artificial work disabled. Capture process-level behavior separately for client and server:

```sh
perf stat -d -- <client benchmark command>
/usr/bin/time -v <client benchmark command>
```

Python server saturation, executor occupancy by long-lived streams, and GIL-limited CPU work must be reported independently from C++ callback performance.
