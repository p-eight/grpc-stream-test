# Repository State

- `minikv.proto` is the canonical API. It deliberately covers unary (`Put`, `Get`), server-streaming (`Watch`), client-streaming (`BulkPut`), and bidirectional-streaming (`Session`) calls.
- This is currently a scaffold: the C++ executable is only a placeholder, and there is no Python server, test suite, or CI workflow.
- `out/python/` contains generated Python code. CMake generates C++ protobuf/gRPC code under `<build>/generated/` and writes only the executable to `out/cpp/`; never hand-edit generated files.
- `.venv/` is a local Python 3.12 environment. Recreate it from `requirements.txt`; generated Python gRPC code requires `grpcio>=1.84.0`.
- `vcpkg.json` is the C++ dependency source of truth. CMake uses vcpkg manifest mode and a static-library triplet; `VCPKG_ROOT` must identify a vcpkg checkout unless the toolchain file is passed explicitly.
- Commit generated Python bindings under `out/python/`. Keep CMake/vcpkg build trees and the platform-specific `out/cpp/grpc-stream-client` executable untracked; `out/cpp/.gitkeep` preserves the output directory.

# Build And Code Generation

Configure from a fresh build directory when changing compiler or vcpkg triplet. On Linux, the compiler shortcut below selects Clang; configuration installs the manifest dependencies and generates C++ protobuf/gRPC sources automatically:

```sh
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DGRPC_STREAM_COMPILER=clang
cmake --build build --target grpc-stream-client
./out/cpp/grpc-stream-client
```

On Linux, use `-DGRPC_STREAM_COMPILER=gcc` for GCC. The standard `-DCMAKE_CXX_COMPILER=<path>` also works when `GRPC_STREAM_COMPILER` is omitted; pair it with an ABI-compatible triplet. Override the platform static triplet with `-DVCPKG_TARGET_TRIPLET=<triplet>` only when required.

Regenerate Python code manually after every `minikv.proto` change:

```sh
./.venv/bin/python -m grpc_tools.protoc -I. --python_out=out/python --grpc_python_out=out/python minikv.proto
```

The Python import path must include the flat generated directory:

```sh
PYTHONPATH=out/python ./.venv/bin/python -c "import minikv_pb2, minikv_pb2_grpc"
```

# Implementation Target

- Implement the client with gRPC C++'s callback API, not synchronous stubs or a manually polled `CompletionQueue`: unary callbacks plus `ClientReadReactor`, `ClientWriteReactor`, and `ClientBidiReactor` for the three streaming shapes.
- Keep each `grpc::ClientContext` and request/response state alive until the unary completion callback or streaming `OnDone`; callbacks can still be in flight after cancellation or deadline observation.
- Every reactor must call `StartCall()`. Keep at most one read and one write in flight, retain write buffers through `OnWriteDone`, and read until `OnReadDone(false)`. Reactions may run concurrently and must not block; operations started outside reactions need balanced client holds so `OnDone` cannot race cleanup.
- Exercise explicit client deadlines and `TryCancel()`. Record cancellation attempts separately because cancellation is best-effort and the terminal status can be something other than `CANCELLED`. In deadline-only scenarios, record an over-deadline delayed response as `DEADLINE_EXCEEDED`.
- Implement the Python server from `out/python/minikv_pb2_grpc.py`. Keep normal MiniKV semantics in memory, including monotonic per-key versions, prefix filtering, snapshots, and `request_id` correlation.
- Make server delay, CPU-heavy work, and injected gRPC errors controllable independently through documented CLI/configuration knobs or invocation metadata. Derive each decision from a seed plus a stable operation ID; a shared seeded RNG is schedule-dependent under concurrency.
- Distinguish sleep-based latency from CPU-heavy work: they test callback scheduling and server contention differently. Error injection should use non-OK gRPC status codes; application-level `SessionReply.error` is a separate scenario.
- If the Python server uses synchronous handlers, account for long-lived streams occupying executor workers and pure-Python CPU work being GIL-limited. Protect concurrent store, version, snapshot, and watcher updates explicitly rather than relying on the GIL.

# Performance Runs

- Benchmark each RPC shape separately before mixed workloads. Record payload size, client concurrency/in-flight limit, stream length, deadline, server worker count, delay/work setting, error rate, and random seed with every result.
- Build the C++ benchmark in Release mode. Run the Python server as a separate process on loopback, warm up before sampling, and exclude channel creation and process startup unless startup latency is the stated measurement.
- Measure end-to-end logical-operation latency with `std::chrono::steady_clock`, from dispatch through the final callback/`OnDone`; do not time only callback bodies. For fixed offered load, also measure scheduled-arrival-to-completion or report queue delay separately to avoid coordinated omission.
- For finite streams, report whole-stream latency and per-message throughput. For open-ended `Watch`, report time to first event, correlated event-delivery latency, and steady-state message rate; its final duration usually only reflects the configured cancellation/deadline.
- Report throughput (`operations/s`, `messages/s`, and bytes/s), latency (`p50`, `p95`, `p99`, max), and counts by final gRPC status, including deadline and cancellation totals. Averages alone hide callback stalls.
- Compare at fixed offered load or fixed concurrency; unlimited submission measures queue growth rather than sustainable throughput. Include a baseline with delay, heavy work, and error injection disabled.
- Use `perf stat -d -- <benchmark command>` for CPU/cache behavior and `/usr/bin/time -v <benchmark command>` for wall time and peak RSS. Profile client and server separately; Python server saturation must not be attributed to the C++ callback implementation.
