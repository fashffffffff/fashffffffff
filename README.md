<p align="center">
  <a href="https://github.com/fashffffffff/flact">
    <img src="./assets/banner.webp" alt="FASH / fashffffffff: Systems & AI Infrastructure (Rust, CUDA, AVX-VNNI, Metal, 0 Crates)" width="100%">
  </a>
</p>

Low-level ML inference runtimes, custom GPU/SIMD kernels, and zero-dependency systems software written in **Rust (`std`)**, **CUDA C++ (SM 8.0+)**, **x86_64 AVX-VNNI**, and **Apple Metal**. Most of my engineering work focuses on pushing sparse Mixture-of-Experts models past conventional VRAM and PCIe bandwidth ceilings on constrained consumer hardware.

<p align="center">
  <a href="https://github.com/fashffffffff/flact">
    <img src="./assets/flact_telemetry.svg" alt="FLACT v0.1.0 measured benchmarks on a 45W RTX 4060 Laptop 8 GB + 32 GB DDR5" width="100%">
  </a>
</p>

### Flagship Project: [FLACT](https://github.com/fashffffffff/flact)

A zero-dependency sparse MoE inference engine and weight compiler (`92.7K` lines of Rust `std` + `28.6K` lines of raw CUDA C++, `0` external crates in `Cargo.lock`). Built to run both fast local coding agents and 320B-scale models on a single 45W laptop:

* **Zero-PCIe-Weight-Transfer execution:** hot experts stay resident in VRAM while cold experts run directly on CPU `x86_64` VEX AVX-VNNI (`vpshufb` + `vpdpbusd`, `Cos = 0.9999995` vs CUDA `__byte_perm` + `__dp4a`) and async `O_DIRECT` NVMe storage.
* **Unified progressive codecs:** custom Zero-LUT 2+1 bit and Q4 Lloyd-Max formats share one 4096-byte aligned layout and RWHT seed across GPU and CPU paths.
* **Long-context speculative serving:** `K8V4` 128K KV cache (`100%` exact Needle-in-a-Haystack up to 118K), `O(1)` WY rollback for recurrent Gated DeltaNet / KDA layers, native MTP drafting, and a pure `std::net` OpenAI-compatible HTTP/SSE server (`tools`/`tool_calls`, `reasoning_content`, prefix caching).

**Links:** [Repository](https://github.com/fashffffffff/flact) · [v0.1.0 Prebuilt Binaries](https://github.com/fashffffffff/flact/releases/tag/v0.1.0) · [Architecture](https://github.com/fashffffffff/flact/blob/main/ARCHITECTURE.md) · [Discussions](https://github.com/fashffffffff/flact/discussions)

<p align="center">
  <img src="./assets/stack_blueprint.svg" alt="Systems Architecture: Silicon and ISA, Memory and Codecs, Zero-Dep Runtime, Shipped Systems" width="100%">
</p>

### Selected Work

| Repository | Stack | Focus |
| :--- | :--- | :--- |
| [**`flact`**](https://github.com/fashffffffff/flact) | `Rust std` · `CUDA` · `AVX-VNNI` | Zero-dependency MoE inference runtime, custom codecs, 128K coding-agent server, and 440 KB Linux thermal guard |
| [**`minecraft-metal-shaders`**](https://github.com/fashffffffff/minecraft-metal-shaders) | `Apple Metal` · `Java` | Native Metal shader pipeline on Apple Silicon (shadows, volumetric clouds, god rays, reflective water, HDR; fork of `mcopt`) |
| [**`fashionlauncher`**](https://github.com/fashffffffff/fashionlauncher) | `C++` · `QML` · `Qt` | Desktop launcher architecture with a redesigned customizable QML frontend on top of Prism Launcher |
| [**`gemini-helper`**](https://github.com/fashffffffff/gemini-helper) | `TypeScript` · `MCP` | Local Model Context Protocol bridge exposing Gemini tooling to CLI coding agents |
| [**`autotyper`**](https://github.com/fashffffffff/autotyper) | `Rust` | Cross-platform global-hotkey OS input automation tool for macOS, Windows, and Linux |

### Open to Roles & GPU Compute Grants

* **Portfolio & 1-Page Resumes:** [fashffffffff.github.io](https://fashffffffff.github.io) · [CV (EN PDF)](https://fashffffffff.github.io/cv/Dinar_CV_EN.pdf) · [CV (RU PDF)](https://fashffffffff.github.io/cv/Dinar_CV_RU.pdf)
* **Engineering Roles:** AI Inference Infrastructure, GPU Kernel Engineering (`CUDA` / `Metal`), Rust Systems, and Performance Optimization (remote or Moscow).
* **Open-Source GPU Compute Grants:** Currently expanding `FLACT` toward `v0.2.0` (pushing `Qwen4-35B-A3B` decode further, adding SM 8.0 / SM 9.0 / SM 12.0 tuned kernels, and running formal perplexity and LiveCodeBench evaluations). Open to H100 / A100 / RTX 5090 compute grants in exchange for reproducible benchmarks, prebuilt releases, and full provider attribution.
* **Contact:** start a thread in [FLACT Discussions](https://github.com/fashffffffff/flact/discussions/1) or reach out via GitHub (`@fashffffffff`).
