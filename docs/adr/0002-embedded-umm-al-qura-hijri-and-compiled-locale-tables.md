# ADR-0002: Compile-Time Postcard Locale Database and Embedded Umm al-Qura Hijri Table

- **Status:** Accepted
- **Date:** 2026-11-26
- **Crate / Modules:** `crates/dateoxide-core/build.rs`, `crates/dateoxide-core/src/locale/mod.rs`, `crates/dateoxide-core/src/umm_al_qura.rs`, `crates/dateoxide-core/src/calendars.rs`

## Context

In `dateparser`, supporting 205 languages and non-Gregorian calendars carries two major runtime costs:

1. **Dynamic Python module explosion:** Each locale lives in an auto-generated Python module. Sweeping 20 languages dynamically imports dozens of `.py` files, inflating process RSS to **+28.66 MB** and taking **456.96 ms**, while mutable `previous_locales` caches grow unboundedly under varied traffic (`#457`, `#1140`).
2. **External Hijri runtime dependencies:** Official Saudi Umm al-Qura Hijri date conversion in Python requires installing third-party packages (`hijridate` / `ummalqura`) that are optional, break offline/minimal installs, and cannot be invoked from standalone Rust (`dateoxide-core`) or inside GIL-free Rayon threads.

## Decision

We embed both the 205-language lexical database and non-Gregorian calendar tables directly into the compiled Rust binary:

1. **Build-time `postcard` binary serialization (`build.rs` -> `locales.bin`):** At compile time, `build.rs` parses `data/locales.json` (`Vec<RawLocale>`) and serializes it into a compact `postcard` binary embedded via `include_bytes!(concat!(env!("OUT_DIR"), "/locales.bin"))`.
2. **Lazy immutable `OnceLock<LocaleRegistry>` + Inverted Token Index (`locale/mod.rs`):** On the first natural-language parse (never during cold import or ISO fast-path parsing), `LocaleRegistry` deserializes `EMBEDDED_LOCALES` once into read-only `CompiledLocale` structs and builds an inverted `FxHashMap` index across exact and diacritic-folded tokens plus Unicode script classifiers (76 Unicode 16.0 `Nd` numeral scripts). Because the registry is strictly immutable after initialization, memory usage stays completely flat (**+9.71 MB** after 20 languages and still **+9.71 MB** after 50,000 unique inputs).
3. **Embedded Umm al-Qura JDN Table (`umm_al_qura.rs`):** All 1,897 official Saudi Umm al-Qura month-start Julian Day Numbers spanning **1343–1500 AH** (`UMM_AL_QURA_JDN: [i32; 1897]`, derived from MIT-licensed `dralshehri/hijridate`) are compiled as a static 7.6 KB constant array alongside pure-Rust Jalali, Minguo, Thai Buddhist Era, and French Republican converters behind the optional `calendars` Cargo feature.

## Consequences

### Positive
- **Zero runtime locale I/O & zero leak:** Process RSS plateaus at **+9.71 MB** across 50,000 unique multilingual parses (`0.00 MB` growth) versus `+28.72 MB` in `dateparser` after just 1,500 inputs.
- **$O(\text{tokens})$ language detection:** Unknown inputs avoid scanning all 205 locales; 20-language sweeps drop from **456.96 ms** to **0.33 ms** (**1,385x faster**).
- **Exact zero-dep Hijri parity:** Verified against `hijridate` across all **3,792/3,792** month-start and month-end dates (1343–1500 AH) with zero external Python or Rust dependencies.

### Trade-offs & Mitigations
- **Binary size:** Embedding `locales.bin` and `UMM_AL_QURA_JDN` adds ~600 KB to the compiled `abi3` wheel / Rust crate. Using compact `postcard` encoding (instead of JSON or generated Rust match trees) keeps compile times fast and wheel sizes small.
- **No dynamic runtime locale mutation:** Callers cannot hot-patch `.py` locale dicts on disk; customization is instead exposed cleanly via `Settings` (`SKIP_TOKENS`, `TIMEZONE_ABBREVIATIONS`, `PARTS_OF_DAY`, custom `detect_languages_function`).
