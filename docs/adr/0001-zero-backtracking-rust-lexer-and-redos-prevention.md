# ADR-0001: Zero-Backtracking Byte Scanner and Linear-Time Relative Pattern Matching

- **Status:** Accepted
- **Date:** 2026-11-26
- **Crate / Modules:** `crates/dateoxide-core/src/fast_path.rs`, `crates/dateoxide-core/src/relative.rs`, `crates/dateoxide-core/src/absolute.rs`

## Context

Python's `dateparser` relies heavily on dynamically compiled `regex` expressions across 205 locales — including over 3,600 `relative-type-regex` patterns — and runs sequential backtracking regex passes over arbitrary untrusted strings. This architecture introduces two severe production failure modes:

1. **Catastrophic backtracking (ReDoS):** Adversarial or noisy inputs such as repeated punctuation runs (`GHSA-rx9v-94ff-9cc2`, `#426`) or 3,000–5,000 character non-date strings stall CPU threads for seconds. In our torture benchmark (`benchmarks/torture_benchmark.py`), 6 ReDoS stress bombs take **7,830.05 ms** in `dateparser 1.5.1`.
2. **Slow common paths:** Structured inputs (ISO-8601, compact ISO `20261126T153000Z`, RFC-2822/3339, numeric delimited dates, Unix timestamps) still incur Python locale initialization and regex scanning overhead (`49.0 ops/sec` uncached on `dateparser 1.5.1`).

## Decision

We split parsing into deterministic, linear-time stages with **zero backtracking regexes on the hot path**:

1. **Byte-level Fast Path (`fast_path.rs`):** Before touching any locale table, `dateoxide-core` scans raw ASCII bytes for ISO-8601 extended/compact formats, ISO week dates (`2026-W48-4`), RFC-2822/3339, delimited numeric dates, compact times (`5:30p.m.`, `09h15`), and Unix epochs. Non-matching inputs fall through in nanoseconds without allocating locale structures.
2. **Structured Prefix/Suffix Relative Matchers (`relative.rs`):** Static analysis of `dateparser`'s 3,621 CLDR `relative-type-regex` definitions showed that 99.97% reduce to `<prefix><NUMBER><suffix>` templates. Instead of compiling regexes, `dateoxide` stores flat `RelativeAffix { prefix, suffix, sign, unit }` records and `FxHashMap<String, Vec<RelativeSpec>>` exact-phrase maps (`relative_exact`), matching in $O(L)$ time relative to input length.
3. **Tokenized Rejection & Overflow Guards:** Invalid prose and punctuation floods are rejected via token-length and punctuation-density bounds plus checked calendar arithmetic (`finalize_datetime_checked`), ensuring `"+999999999999999 days ago"` returns `None` cleanly instead of overflowing.

## Consequences

### Positive
- **ReDoS immunity:** All 6 torture ReDoS bombs execute in **4.97 ms** total (vs. **7,830.05 ms** in `dateparser 1.5.1`, **1,575x faster**).
- **Throughput:** Uncached ISO/numeric throughput reaches **352,460 ops/sec** single-threaded (**7,200x** vs. `dateparser`) and **1,503,465 ops/sec** with Rayon batching (**30,711x**).
- **Cold-path isolation:** Pure ISO workloads never deserialize the 205-locale database (`+0.89 MB` RSS vs. `+13.43 MB` in `dateparser`).

### Trade-offs & Mitigations
- **Edge-case expressiveness:** Arbitrary regex patterns not expressible as prefix/suffix/token rules require explicit parser handlers (e.g., fractional durations, conversational phrases in `nlp.rs`, date ranges in `ranges.rs`). Each handler is covered by differential tests against upstream `scrapinghub/dateparser` test vectors (`tests/test_dateparser_bugs.py`, 3,710 Python tests total).
- **Maintenance:** Any new CLDR relative shape must map to `RelativeAffix` or a dedicated rule; our build-time locale compiler validates schema invariants during `cargo build`.
