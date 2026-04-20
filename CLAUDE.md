# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

C++23 TPC-C benchmark for PostgreSQL, ported from the YDB CLI implementation. Features a coroutine-based terminal model, live TUI (ftxui), and per-transaction consistency checks. Requires **Clang 16+** (tested with Clang 20); GCC needs `-fcoroutines` and is best-effort.

## Build

Submodules must be initialized before the first build — CMake adds them via `add_subdirectory` (see `.gitmodules`: fmt, spdlog, gflags, libpqxx, ftxui, googletest).

```
git submodule update --init
cmake -B build -DCMAKE_CXX_COMPILER=clang++-20 -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc)
```

Key CMake flags:
- `-DTPCC_USE_TCMALLOC={AUTO|ON|OFF}` — link `tcmalloc`/`tcmalloc_minimal` directly into the binary (no `LD_PRELOAD`). AUTO is the default.
- If `third_party/ftxui` is absent, `TPCC_HAS_TUI` is turned off automatically and the TUI sources (`runner_tui.*`, `import_tui.*`, `tui_base.*`, `scroller.*`, `logs_scroller.*`) are excluded. Gate any TUI-touching code on `#ifdef TPCC_HAS_TUI`.
- If `third_party/googletest` is absent, the `tpcc_tests` and `tpcc_pg_tests` targets are skipped silently.

CI (`.github/workflows/test.yml`) builds fmt/spdlog/libpqxx from source and installs them to `/tmp/deps/*` rather than using submodules — if you add a new third-party dep, mirror that pattern or CI will fail.

## Run / exercise

```
./build/tpcc init          -w N                 # create schema (tables + indexes)
./build/tpcc import        -w N -t M            # bulk-load data (M = importer threads)
./build/tpcc check         -w N [--after-import] # consistency checks (stricter flavour post-import)
./build/tpcc run           -w N --duration=MIN  # benchmark
./build/tpcc clean                               # drop all TPC-C tables
```

Default connection: `host=localhost dbname=tpcc user=postgres`. Override with `--connection=...`. `--path=<schema>` scopes tables to a PostgreSQL schema (`search_path` otherwise). Short flags `-w/-t/-m/-p` are rewritten to long form in `main.cpp::PreprocessArgs` before gflags sees them — add any new short flag there.

Simulation mode (no real TPC-C logic, useful for stressing the coroutine/IO stack):
```
./build/tpcc run --simulate-ms=50 --duration=1 --no-tui       # pure sleep, no DB
./build/tpcc run --simulate-select1=5 --duration=1            # SELECT 1 loop
```

## Tests

```
# Unit tests (no DB needed)
cmake --build build --target tpcc_tests -j$(nproc) && ./build/tpcc_tests
./build/tpcc_tests --gtest_filter='TimerQueueTest.*'          # single suite/test

# Integration tests (need running Postgres)
docker compose up -d                                          # Postgres 18, tmpfs, tpcc_test db
PGHOST=localhost PGUSER=postgres PGPASSWORD=postgres \
    TPCC_BIN=./build/tpcc tests/smoke_test.sh                 # end-to-end init→import→check→run→check→clean
TPCC_WAREHOUSES=5 TPCC_DURATION=1 tests/smoke_test.sh         # overrides

cmake --build build --target tpcc_pg_tests -j$(nproc)
TPCC_TEST_CONNECTION="host=localhost dbname=tpcc_test user=postgres password=postgres" \
    ./build/tpcc_pg_tests                                     # per-transaction correctness

# Via CTest (PG-dependent tests are labelled "pg")
ctest --test-dir build -L pg
ctest --test-dir build -LE pg                                 # exclude PG tests
```

`tests/smoke_test.sh` creates a uniquely named database `tpcc_smoke_$$`, so parallel runs don't collide; it cleans up on exit via `trap`. `tests/stress_test.sh` and `tests/path_test.sh` also rely on `TPCC_BIN` and a live Postgres.

## Architecture

The runtime is a custom **coroutine + thread-pool** stack built on top of `libpqxx`; terminals are sequential async flows rather than callback chains.

**Layering (bottom up):**
- `future.h` — home-grown `TFuture<T>` / `TPromise<T>`; the `TSharedState` supports both blocking `Get()` and `Subscribe(callback)`. This is the async glue between blocking pqxx calls (on the IO pool) and the coroutine task queue.
- `task_queue.h`/`task_queue.cpp` — `ITaskQueue` schedules coroutine continuations across N threads. Each terminal has a `threadHint` for sticky scheduling. Core awaitables live here: `TSuspend` (timer sleep), `TSuspendWithFuture<T>` (resume on future completion), `TYield`, `TTaskHasInflight` (backpressure), `TTaskReady` (jump to correct thread). Timers go through `timer_queue.h`; intra-thread queues use `spsc_circular_queue.h`.
- `thread_pool.h` + `pg_connection_pool.{h,cpp}` — blocking `libpqxx` calls run on a separate `TThreadPool` (`IExecutor`); coroutine threads never block on IO. `PgConnectionPool` owns a fixed set of `pqxx::connection`s and issues `PgSession`s via RAII `SessionGuard`; `CancelAll()` is called during shutdown to unblock stuck queries.
- `pg_session.{h,cpp}` — wraps a `pqxx::connection` + lazy repeatable-read `SnapshotTxn`. All `Execute*` methods return `TFuture<...>` — they post work onto the IO executor; the awaiting coroutine resumes on its task-queue thread via `TSuspendWithFuture`. Shutdown flag short-circuits in-flight queries.

**Business logic:**
- `transactions.h` declares five TPC-C transactions (`GetNewOrderTask`, `GetDelivery…`, `…OrderStatus`, `…Payment`, `…StockLevel`) plus `GetSimulationTask`; each returns `TFuture<bool>` (true = committed, false = retryable failure). Implementations live in `transaction_*.cpp` and share helpers from `common_queries.{h,cpp}`. `TUserAbortedException` models the 1% TPC-C "user abort" branch.
- `terminal.{h,cpp}` — one `TTerminal` coroutine per warehouse×district slot (`TERMINALS_PER_WAREHOUSE = 10` from `constants.h`). It picks a transaction by weight (`NEW_ORDER_WEIGHT = 45%`, `PAYMENT_WEIGHT = 43%`, etc.), runs keying + think time unless `--no-delays`, records latency into `TTerminalStats` (three histograms: pure SQL, business, full-with-think-time).
- `runner.{h,cpp}` — orchestrates `run`: builds the task queue, the connection pool, spawns terminals, handles warmup (adaptive when `--warmup=0`, skippable), collects per-thread stats, and drives either `runner_tui` or a plain console reporter. `InitLogging()` and the global interrupt source live in `util.{h,cpp}` / `log_backend.{h,cpp}`.
- `init.{h,cpp}`, `import.{h,cpp}`, `clean.{h,cpp}`, `check.{h,cpp}` — schema DDL, parallel COPY-based bulk import (with `import_tui` for progress), DROP, and the TPC-C invariants checker (separate strict path for freshly loaded data via `--after-import`).

**TUI** uses `ftxui`. `tui_base.*` is shared; `runner_tui.*` renders live tpmC/latency while the benchmark runs; `import_tui.*` renders the import progress. TUI targets are compiled only when `TPCC_HAS_TUI=1`.

**Entry point** (`main.cpp`) pre-processes argv (extracts subcommand, rewrites short flags), parses gflags, then dispatches to `RunInit/RunImport/RunBenchmark/RunClean/RunCheck`. Exit code reflects `GetGlobalErrorVariable()` so async failures from background work are surfaced.

### Extra executables
- `coroutines_vs_threads` (under `src/coroutines_vs_threads/`) — microbenchmark comparing OS-thread scheduling vs coroutine user-space scheduling. Built in the main `CMakeLists.txt`; it reuses `histogram.cpp`, `task_queue.cpp`, `log_backend.cpp`, `util.cpp` and is compiled with `TPCC_NO_SPDLOG` (no spdlog dependency — `log.h` has a `TPCC_NO_SPDLOG` fallback path). Keep that compatibility if you touch those files.

## Conventions

- Code lives in `namespace NTPCC`. Types follow the legacy YDB convention (`T`-prefixed structs/classes, `E`-prefixed enums, `I`-prefixed interfaces — e.g. `TFuture`, `TTerminal`, `ETransactionType`, `ITaskQueue`).
- Blocking DB operations must never run on a task-queue thread; always go through `PgSession::Execute*` → IO executor → `co_await TSuspendWithFuture{...}`. If you add a new blocking primitive, wire it the same way.
- `TTerminal` is `alignas(64)` and non-movable/-copyable to keep per-terminal state on its own cache line.
- Stats histograms are guarded by `TSpinLock` (see `TTerminalStats::TTransactionStats`); counter updates use relaxed atomics. Preserve that pattern — new metrics should be lockless where possible or share the existing `HistLock`.
- `log.h` has two modes: full `spdlog` and a `TPCC_NO_SPDLOG` fallback used by `tpcc_tests` and `coroutines_vs_threads`. Use the `LOG_I/LOG_W/LOG_E/LOG_D/LOG_T` macros so both modes keep working.
