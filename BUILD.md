# Operator Overview corresponding source

The FM1 Rust files under `source/work/fm1-rust` are the local source snapshot based on `6dc43d294c897097c93b8421c222e7df335f181d` of [fm1-rust](https://github.com/fm1-rust/fm1-rust), including local source, linker and runtime changes. The WaveGraph snapshot uses `4596000694851fdad3443d6dbc51e7947cc54ba0` of [WaveGraph](https://github.com/fm1-rust/wavegraph). These are firmware dependency subsets. The original Git repositories retain their development history.

Use PI32V2 Rust 1.100.0-1 with rust-src and PI32V2 LLVM 23.1.5-5. From `source`, set `RUSTC` and `PI32V2_BIN` to the installed toolchain paths. The PowerShell commands below assume `PI32V2_BIN` points to the LLVM bin directory.

```powershell
$env:RUSTC_BOOTSTRAP = '1'
$env:CARGO_TARGET_PI32V2_NONE_LINKER = Join-Path $env:PI32V2_BIN 'ld.lld.exe'
$env:CARGO_ENCODED_RUSTFLAGS = @(
    '-C', ('link-arg=-T' + (Resolve-Path firmware/cpu1-bench/fm1-patch-bank.ld).Path),
    '-C', 'link-arg=--wrap=_start',
    '-C', 'llvm-args=-pi32v2-large-program=true'
) -join [char]31
cargo build --locked --release --manifest-path firmware/cpu1-bench/Cargo.toml --features usb-pcm-pool --target work/fm1-rust/fm1/targets/pi32v2-none.json --target-dir target '-Zbuild-std=core,compiler_builtins' -Zbuild-std-features=compiler-builtins-mem -Zjson-target-spec
fm1 package --app-only target/pi32v2-none/release/fm1-cpu1-fm-bench
```

The `fm1` host packager is available from the upstream BSP repository. Application firmware is the only binary payload shipped here.

The original workspace rebuild matched the packaged Operator Overview .fwsc byte for byte. A build from the extracted ZIP also succeeded. That build produced a different .fwsc checksum and a payload four bytes larger, so the build is not verified to be byte-reproducible across directories.
