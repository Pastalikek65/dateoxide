# ADR-0003: PyO3 GIL-Free Rayon Batching and PEP 562 Lazy Submodules

- **Status:** Accepted
- **Date:** 2026-11-27
- **Crate / Modules:** `crates/dateoxide-py/src/lib.rs`, `python/dateoxide/__init__.py`, `python/dateoxide/_dateoxide.pyi`

## Context

`dateoxide` must serve two contrasting Python workloads simultaneously:

1. **Short-lived CLI / serverless / microservice invocations:** Cold import latency and baseline RAM matter directly. Importing `dateparser 1.5.1` eagerly loads `regex`, `pytz`/`tzlocal`, calendar adapters, and utility submodules, taking **87.98 ms** and **+8.01 MB** RSS before a single date is parsed.
2. **High-volume ETL / log ingestion pipelines:** Parsing millions of timestamps in Python loops hits both Python per-call FFI overhead and CPython's Global Interpreter Lock (GIL), leaving multi-core CPUs idle.

## Decision

We designed the Python/Rust boundary around three principles:

1. **PEP 562 Lazy Submodule Loading (`python/dateoxide/__init__.py`):** Top-level `import dateoxide` binds only the compiled Rust extension symbols (`_dateoxide`). Optional Python compatibility modules (`calendars`, `conf`, `custom_language_detection`, `date`, `freshness_date_parser`, `search`, `timezone_parser`, `utils`) and `Settings`/`PartOfDay` helpers are resolved lazily on first attribute access via module-level `__getattr__` and cached in `globals()`.
2. **GIL-Free Parallel Batch APIs (`parse_batch`, `parse_batch_timestamps`):** Rather than calling `parse()` inside a Python `for` loop, batch entrypoints collect references/strings once under the GIL, release the GIL via `py.allow_threads(|| ...)`, and fan out across CPU cores using `rayon::prelude::*` (`par_iter`). `parse_batch_timestamps` returns raw `list[float | None]` UTC POSIX timestamps to avoid constructing intermediate Python `datetime` objects in analytics pipelines.
3. **Single `cp39-abi3` Wheel + Strict `.pyi` Stubs:** `crates/dateoxide-py` targets PyO3 `abi3-py39` so one compiled binary per OS/arch serves Python 3.9 through 3.13+, paired with `py.typed` and `mypy --strict` + `mypy.stubtest`-verified `.pyi` stubs.

## Consequences

### Positive
- **16.0x faster cold import:** `import dateoxide` takes **5.51 ms** and **+0.75 MB** RSS (vs. **87.98 ms** and **+8.01 MB** for `dateparser 1.5.1`).
- **Multi-core ETL throughput:** `parse_batch` reaches **1.50M/s** on ISO (**30,711x** vs. `dateparser`), **422,937/s** on multilingual auto-detect (**1,379x**), and **2.06M/s** on invalid/ReDoS prose (**20,141x**) while allowing other Python threads to run concurrently.
- **Zero-friction packaging:** Building 6 `abi3` targets covers Linux (`manylinux` + `musllinux`, x86_64/aarch64), macOS (x86_64/arm64), and Windows (x64) across 5+ CPython minor versions.

### Trade-offs & Mitigations
- **Small-batch overhead:** Rayon thread-pool dispatch adds a few microseconds on tiny batches (`< 64` items); single-item calls (`parse`, `DateDataParser.parse`) stay strictly single-threaded without Rayon overhead.
- **Type-checker visibility for lazy imports:** Static type checkers do not execute `__getattr__`; we pair `__getattr__` with `if TYPE_CHECKING:` imports and explicit `__init__.pyi` / `_dateoxide.pyi` stubs validated on every CI run via `mypy --strict` and `mypy.stubtest`.
