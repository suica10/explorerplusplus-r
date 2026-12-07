# Explorer++ (C++) vs Rust rewrite — measured benchmark

Date: 2026-12-07. Question: if Explorer++ were rewritten in Rust, would there be *measurable* benefits? Method: run the real Explorer++ 1.4.0 on the user's machine, build a minimal Rust file-manager probe doing the same core shell work, and measure both with the same harness.

## Machine and environment

| Item | Value |
|---|---|
| Machine | **IDEA_PAD (home laptop)** — the desktop PC was unreachable (SSH "Connection closed by UNKNOWN port 65535", the known Tailscale-off/VPN symptom), so the fallback laptop was used for *all* measurements |
| CPU | AMD Ryzen 5 7530U with Radeon Graphics |
| RAM | 13.9 GiB |
| OS | Microsoft Windows 11 Home (64-bit) |
| Explorer++ | Official 1.4.0 x64 release zip (derceg/explorerplusplus, tag `version-1.4.0`) |
| Rust toolchain | rustup install 20.2 s; cargo 1.100.1 / rustc 1.100.1, `stable-x86_64-pc-windows-gnu` — **deviation from plan**: the laptop has no Visual Studio / MSVC build tools, so the MSVC host toolchain could not link; the GNU host toolchain (bundled MinGW linker) was used instead. Size/memory impact of gnu-vs-msvc for a program like this is small, but it is a deviation and is recorded as one. |

Measurement harness (identical for both apps): 5 launches; per launch, start the process, wait for readiness, settle 3 s, sample `Get-Process` (WorkingSet64, PrivateMemorySize64, HandleCount, Threads), kill. Reported values are medians of 5.

**Session-0 caveat**: everything ran over SSH / scheduled tasks in session 0. The processes allocate and run normally, but there is no interactive desktop: `MainWindowHandle` stayed 0 for **both** apps in all runs, so "startup time" could not be measured as time-to-window. Instead it is measured as **time from process start until CPU quiescence** (TotalProcessorTime stops advancing for 300 ms) — the same proxy applied to both apps.

## Results

### Executable size

| Binary | Bytes | MiB |
|---|---:|---:|
| Explorer++.exe (C++, 1.4.0 x64) | 4,100,096 | 3.91 |
| Explorer++ whole release folder (exe + help/readme/license) | 4,906,614 | 4.68 |
| Rust probe, default `cargo build --release` | 1,236,009 | 1.18 |
| Rust probe, size-optimized (opt-level="z", LTO, codegen-units=1, panic="abort", strip) | **264,704** | **0.25** |

### Idle memory / handles / threads (medians of 5, after 3 s settle)

| Metric | Explorer++ (C++) | Rust probe (optimized) | Delta |
|---|---:|---:|---:|
| Working set | 27.19 MB | 17.95 MB | −34% |
| Private memory | 7.68 MB | 4.93 MB | −36% |
| Handles | 495 | 286 | −42% |
| Threads | 20 | 11 | −45% |

Raw runs — Explorer++ WS: 27.21 / 27.27 / 27.18 / 27.19 / 27.18 MB (very stable). Rust probe WS: 18.37 / 17.86 / 17.86 / 17.95 / 17.95 MB.

### Startup time (CPU-quiescence proxy, medians of 5)

| App | Median | Range | Note |
|---|---:|---:|---|
| Explorer++ | **589 ms** | 549–704 ms | Opens its start folder, then idles |
| Rust probe | 1,270 ms | 584–3,293 ms | **Not like-for-like** — see below |

The probe enumerates **two** folders (C:\Windows *and* C:\Windows\System32, 4,577 items with per-item icon lookups, ≈1.85 s of work) *before* creating its window; Explorer++ only loads its start folder at startup. The probe's startup figure is therefore dominated by work Explorer++ doesn't do at launch, and its variance tracks the shell icon cache (first run 3,293 ms). **Conclusion: no honest head-to-head startup winner can be declared from this data.** What can be said: Explorer++ reaches idle in ~0.6 s; the Rust probe, doing strictly more upfront work, reaches idle in ~1.3 s median.

### Enumeration workload (Rust probe only)

| Folder | Items | Time | Per item |
|---|---:|---:|---:|
| C:\Windows | 111 | 69 ms | 0.62 ms |
| C:\Windows\System32 | 4,577 | 1,783 ms | 0.39 ms |

Each item costs a directory read plus one `SHGetFileInfoW` system-icon-index lookup. Explorer++ has no CLI benchmark mode and its list-fill time is not externally observable in session 0, so **no head-to-head list-timing was measured** — inventing one would require UI automation on an interactive desktop.

## Honest analysis

**Real, measured differences**
- **Binary size**: even the *default* Rust build is 3.3× smaller than Explorer++.exe; the optimized build is 15× smaller. Part of this is the feature gap (below), but a Rust file-manager core genuinely starts from a much smaller footprint — no CRT baggage, dead-code elimination and LTO are effective, and the binary is self-contained.
- **Idle footprint**: the probe idles ~9 MB lighter in working set, ~2.7 MB lighter in private memory, with ~200 fewer handles and half the threads. Direction is real; magnitude is inflated by the feature gap.

**What Rust does NOT improve (visible in the numbers)**
- Most of both processes' working set is the *same shared Windows code* — shell32, comctl32, the icon cache, common controls. A Rust file manager still lives in Win32: same controls, same shell, same per-item icon costs (the enumeration timings above are bounded by `SHGetFileInfoW` and the disk, not by the language). Expect a full Rust Explorer++ to land much closer to the C++ original's memory than to this probe's.
- Startup of a shell app is dominated by shell/COM initialisation and icon resolution, not by native code speed. Nothing in these measurements suggests a rewrite makes folder-opening feel faster.

**Feature-gap caveat (do not over-claim)**
The probe is one window, one list box, one folder listing. Explorer++ 1.4.0 additionally has tabs, a folder tree, address bar, search, preview, thumbnails, shell context-menu hosting (third-party extensions), drag & drop, settings, localisation, and two decades of shell edge-case handling. The size/memory deltas above are an *upper bound* of the language effect, not a prediction for a feature-complete rewrite. Also note 1.4.0 is a January 2024 build; upstream master is actively developed (commits as of 2026-12-06), so the C++ baseline is a release snapshot, not the current code.

**Where Rust's benefits actually are (qualitative, not measured here)**
- **Memory-safety bug class**: Explorer++ is raw C++ parsing untrusted shell data (file names, metadata, third-party shell extensions); use-after-free / buffer-overflow bugs are the historically recurring class in such code. Safe Rust eliminates that class outside `unsafe` FFI boundaries (the probe's FFI surface is ~15 functions).
- **Concurrency**: fearless threading for background enumeration/thumbnailing without data-race risk.
- **Distribution**: single static binary, no redistributables, reproducible cargo builds, easy CI — the "road maintenance" (nightly builds, installers) gets simpler.
- **Cost side**: the shell-integration depth (context menus, namespace extensions, drag & drop semantics) must be re-earned through FFI; that, not the language, is the multi-month part of a rewrite.

## Bottom line

Measured: a Rust file-manager core is **dramatically smaller** (0.25 MB optimized vs 3.91 MB) and **measurably lighter at idle** (~⅓ less memory/handles in probe form), with **no measurable speed advantage** where the shell dominates (startup, enumeration). The strongest case for Rust is not in these numbers — it is the elimination of the memory-unsafety bug class and cheaper build/distribution infrastructure. A rewrite justified on performance alone would be over-claiming; a rewrite justified on safety + maintainability + release engineering is honest.

## Artifacts

- Harness and sources: `~/workspace/explorerpp-rust/` (bench.ps1, probe/src/main.rs, build scripts)
- On the laptop: `C:\Users\new_o\epp-bench\` (Explorer++ 1.4.0, both probe builds, logs, probe-result.txt)
