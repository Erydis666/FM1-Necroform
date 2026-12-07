# Third-party notices

- FM1 Rust BSP, copyright 2026 FM-1 Rust Developers. The original MIT terms are in the individual crates under `source/work/fm1-rust`. The BSP also contains MPL-2.0 files, including code adapted from Felucca, copyright 2026 Leo Kuroshita (@kurogedelic), Hügelton Instruments. The MPL-covered source, including local modifications, is in that same directory. File notices and the MPL-2.0 text are included. Recipients can use and redistribute that source under MPL-2.0.
- WaveGraph uses Apache-2.0 OR MIT. Both texts and the original copyright notices are provided under `source/work/wavegraph/wavegraph-fm1`.
- The DX7 routing table adapts Google Inc.'s 2012 `fm_core.cc` from [music-synthesizer-for-android](https://github.com/google/music-synthesizer-for-android/blob/master/app/src/main/jni/fm_core.cc). The adaptation converts the routing to operator masks and Yamaha operator numbers. No separate NOTICE file was listed at the upstream repository root or in the JNI source directory. The Apache-2.0 text and the table's existing attribution are included.
- Rust `core` and compiler builtins and the PI32V2 LLVM toolchain notices are in `licenses/rust` and `licenses/llvm`, copied from the installed toolchain distributions.
- The table below records a conservative Cargo dependency inventory for the locked PI32V2 firmware build. It also covers host-side macro dependencies that appear in the graph. Original registry licence and notice files are under `licenses/registry`. Embedded Graphics Core and RTIC omitted their licence files from these crate archives. Their MIT terms and upstream copyright lines are supplied. The RTICx archives likewise omit the licence file. Their manifests declare MIT, and the MIT text and manifest attribution are supplied. The exact upstream RTICx copyright line could not be verified and should be checked against the tagged upstream licence before public posting. Midly 0.5.3's manifest declares the Unlicense, whose standard text is supplied because the crate archive omits it.

| Dependency | Upstream licence |
| --- | --- |
| az-1.2.1 | MIT/Apache-2.0 |
| byteorder-1.5.0 | Unlicense OR MIT |
| cfg-if-1.0.5 | MIT OR Apache-2.0 |
| critical-section-1.2.0 | MIT OR Apache-2.0 |
| darling-0.20.11 | MIT |
| darling_core-0.20.11 | MIT |
| darling_macro-0.20.11 | MIT |
| derive_builder-0.20.2 | MIT OR Apache-2.0 |
| derive_builder_core-0.20.2 | MIT OR Apache-2.0 |
| derive_builder_macro-0.20.2 | MIT OR Apache-2.0 |
| embedded-graphics-core-0.4.1 | MIT OR Apache-2.0 |
| embedded-hal-1.0.0 | MIT OR Apache-2.0 |
| embedded-hal-async-1.0.0 | MIT OR Apache-2.0 |
| embedded-hal-bus-0.3.0 | MIT OR Apache-2.0 |
| embedded-hal-nb-1.0.0 | MIT OR Apache-2.0 |
| fastrand-2.5.0 | Apache-2.0 OR MIT |
| fm1-0.2.4 (local source) | MIT AND MPL-2.0 |
| fm1-assets-0.2.0 (local source) | MIT |
| fm1-audio-0.2.1 (local source) | MIT |
| fm1-graphics-0.2.0 (local source) | MIT |
| fm1-rticx-0.2.1 (local source) | MIT |
| fnv-1.0.7 | Apache-2.0 / MIT |
| fugit-0.6.0 | MIT OR Apache-2.0 |
| futures-core-0.3.34 | MIT OR Apache-2.0 |
| futures-task-0.3.34 | MIT OR Apache-2.0 |
| futures-util-0.3.34 | MIT OR Apache-2.0 |
| gcd-2.3.0 | MIT/Apache-2.0 |
| getrandom-0.4.3 | MIT OR Apache-2.0 |
| hash32-0.3.1 | MIT OR Apache-2.0 |
| heapless-0.9.4 | MIT OR Apache-2.0 |
| heck-0.4.1 | MIT OR Apache-2.0 |
| heck-0.5.0 | MIT OR Apache-2.0 |
| ident_case-1.0.1 | MIT/Apache-2.0 |
| midly-0.5.3 | Unlicense |
| nb-1.1.0 | MIT OR Apache-2.0 |
| once_cell-1.21.4 | MIT OR Apache-2.0 |
| pin-project-lite-0.2.18 | Apache-2.0 OR MIT |
| portable-atomic-1.15.0 | Apache-2.0 OR MIT |
| proc-macro2-1.0.107 | MIT OR Apache-2.0 |
| quote-1.0.47 | MIT OR Apache-2.0 |
| rtic-common-1.3.0 | MIT OR Apache-2.0 |
| rtic-sync-1.6.1 | MIT OR Apache-2.0 |
| rtic-time-3.0.0 | MIT OR Apache-2.0 |
| rticx-async-pass-0.2.1 | MIT |
| rticx-core-0.2.0 | MIT |
| rticx-pi32v2-0.2.0 (local source) | MIT |
| rticx-pi32v2-macro-0.2.0 (local source) | MIT |
| rticx-spsc-0.2.0 | MIT |
| rticx-sw-pass-0.2.0 | MIT |
| stable_deref_trait-1.2.1 | MIT OR Apache-2.0 |
| static_cell-2.1.1 | MIT OR Apache-2.0 |
| strsim-0.11.1 | MIT |
| syn-2.0.119 | MIT OR Apache-2.0 |
| tempfile-3.27.0 | MIT OR Apache-2.0 |
| thiserror-1.0.69 | MIT OR Apache-2.0 |
| thiserror-impl-1.0.69 | MIT OR Apache-2.0 |
| unicode-ident-1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 |
| wavegraph-audio-0.1.0 (local source) | Apache-2.0 OR MIT |
| wavegraph-core-0.1.0 (local source) | Apache-2.0 OR MIT |
| wavegraph-dsp-0.1.0 (local source) | Apache-2.0 OR MIT |
| wavegraph-fm1-core-0.1.0 (local source) | Apache-2.0 OR MIT |
| wavegraph-sample-0.1.1 | Apache-2.0 OR MIT |
| wavegraph-sample-0.1.1 (local source) | Apache-2.0 OR MIT |
| windows-link-0.2.1 | MIT OR Apache-2.0 |
| windows-sys-0.61.2 | MIT OR Apache-2.0 |
