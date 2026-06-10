# 🍋 Lemonade v10.7.0 — "The Big One"

**Release date:** June 10, 2026

Lemonade v10.7.0 is our biggest release yet — packed with new backends, server-side AI orchestration, security hardening, and a brand-new benchmarking tool. Here's what's new:

---

## ✨ New Features

### 🏋️ `lemonade bench` — Benchmark Your Models
Run performance benchmarks directly from the CLI. Test chat completion speed across backends, context sizes, and predefined scenarios. Compare results side-by-side and export to JSON.

```bash
lemonade bench Qwen3-0.6B-GGUF Qwen3.5-1.5B-GGUF --compare
```

### 🟢 llamacpp:cuda — NVIDIA GPU Inference
Run llama.cpp models on NVIDIA GPUs via CUDA. Downloads per-Compute-Capability binaries automatically, detects your GPU via `nvidia-smi`, and handles `.7z` archive extraction on Windows. Works on Linux and Windows, including RTX 50 (Blackwell) and Optimus/PRIME offload laptops.

### 🟣 sd-cpp:cuda — NVIDIA Image Generation
sd-cpp image generation now runs on NVIDIA GPUs via CUDA, complementing the existing ROCm and Metal backends.

### 🟣 sd-cpp:vulkan — Vulkan Image Generation
New Vulkan backend for sd-cpp on Windows and Linux x86_64. Enables image generation on AMD and NVIDIA GPUs using Vulkan.

### 🤖 Server-Side Omni Collection Orchestration
Omni collections (LMX-Omni-52B-Halo, LMX-Omni-5.5B-Lite) now orchestrate server-side — any OpenAI-compatible client (including **Open WebUI**) can drive image generation, image editing, text-to-speech, and streaming tool calls. Collections also appear in `/v1/models` and Ollama `/api/tags`.

### 📊 Prometheus Metrics Endpoint
New `/metrics` endpoint with per-model counters, aggregate telemetry, system utilization (CPU, GPU, VRAM, NPU), and forwarding of llama.cpp backend metrics. Compatible with Prometheus/Grafana dashboards.

```bash
curl http://localhost:43801/metrics
```

### 🐧 Linux ARM64 Support
llamacpp:cpu and llamacpp:vulkan backends now ship for Linux ARM64/aarch64. Vulkan is the default on ARM64 Linux. CI validates builds and tests on ubuntu-24.04-arm.

### 🪟 WSL ROCm Support
AMD GPUs on WSL are now detected via `/dev/dxg` and the HSA runtime. New Docker configuration for running Lemonade on WSL with ROCm GPU passthrough. See the updated Docker install guide.

### 📋 Improved `lemonade list`
The default `lemonade list` output is now split into two sections — **Local** (downloaded models) and **Available for Download** (registry models you don't have yet). The `--downloaded` flag preserves the old flat-table behavior for scripts.

### 🔐 SHA256 Download Verification
Model and backend downloads now verify SHA256 and Git blob SHA1 hashes. Corrupted or incomplete cached files are detected and automatically redownloaded.

---

## 🔒 Security

- **Prompt injection defense** — MarkdownMessage and Tauri `openExternal` handlers now validate URL schemes, blocking `file://`, `smb://`, `javascript:`, and other dangerous schemes
- **WebSocket localhost-only by default** — The WebSocket server now binds to `127.0.0.1` instead of `0.0.0.0` unless explicitly configured otherwise
- **Path traversal fixes** — Hardened the NPU cache download and `/web-app/` static asset route against path traversal attacks
- **Runtime directory hardening** — Replaced hardcoded `/tmp` paths with Lemonade-managed cache directories and proper XDG_RUNTIME_DIR setup across backends and CI

---

## 🐛 Notable Bug Fixes

- **Kokoro TTS voices fixed** — Non-US voices no longer produce garbled audio (ESPEAK_DATA_PATH construction)
- **Multi-checkpoint models** — Models with VAEs, mmproj, etc. now correctly report download status (previously marked "Downloaded" when only the main checkpoint was present)
- **OpenAI server** — Models placed in `extra_models_dir` are now served without attempting a Hugging Face download
- **CUDA Blackwell support** — Fixed GPU detection on RTX 50 / RTX PRO series, including Optimus/PRIME offload laptops
- **Snap confinement** — CUDA GPU detection works under snap strict confinement via NVML fallback
- **Download speed display** — Fixed corrupted speed/ETA display during the finalization phase
- **GGUF model resolution** — Models with quant tokens in the middle of the filename (e.g. `Qwen3.6-27B-MTP-IMAT-IQ4_XS-Q8nextn.gguf`) now resolve correctly

---

## ⚡ Performance & Reliability

- **Cache-first downloads** — Model pulls now use cached versions by default, avoiding unnecessary Hugging Face round-trips. Use `lemonade pull` (explicit) to force an HF check
- **Hugging Face snapshot optimization** — Reuses cached snapshots when only metadata/README changes upstream
- **GUI speed boost** — Removed redundant `refreshModels()` calls that flooded the server with ~4 requests/sec during model pulls
- **vLLM startup timeout** — Increased default global timeout from 300s to 600s for large model loading
- **CI consolidation** — Reduced Hugging Face and GitHub download rate limiting with consolidated workflows and HUGGINGFACE_ACCESS_TOKEN

---

## 🧹 Breaking Changes & Deprecations

- **LEMONADE_* environment variables removed** — The env-var migration path is permanently gone. Use `config.json` or `lemonade config set` for all configuration. See the updated Docker and llamacpp docs for the new patterns.
- **`/internal/*` endpoints now accept remote connections** — Gated by admin-key authentication. A startup warning fires when binding to a non-loopback host without a key.
- **`lemonade list` default output changed** — Now shows two sections (Local + Available). Use `--downloaded` for the old flat-table format.

---

## 📦 New & Updated Models

- **LFM2.5-8B-A1B** — LiquidAI's LFM2.5 model (GGUF, llamacpp)
- **Gemma-4-12B-it** — Google's Gemma 4 with tool-calling support (unsloth quantization)
- **Qwen3-0.6B-GGUF** — Updated example in API docs (replaces Qwen2.5-0.5B)

## 🔧 Backend Version Updates

- **llama.cpp** — vulkan/cpu/metal → b9585, rocm-stable → b9586, rocm-nightly → b1292, CUDA → b9549
- **sd-cpp** — master-672-1f9ee88 (across cpu, rocm-stable, vulkan, metal)
- **FLM NPU** — v0.9.43

---

## 🙏 Shout Outs

Huge thanks to everyone who made this release possible:

- **[@fl0rianr](https://github.com/fl0rianr)** — Security reviews, Vulkan backend testing across multiple GPUs, CI fixes, the Prometheus metrics foundation, and countless code reviews. The backbone of this release.
- **[@kenvandine](https://github.com/kenvandine)** — Architectural guidance on CUDA consolidation, hands-on snap testing on mixed-architecture hardware, and ARM64 CI validation.
- **[@superm1](https://github.com/superm1)** — Security hardening (prompt injection, WebSocket binding, /tmp cleanup), cache-first download logic, and the LEMONADE_* env var removal.
- **[@ckuethe](https://github.com/ckuethe)** — Vulkan backend implementation for sd-cpp.
- **[@bitgamma](https://github.com/bitgamma)** — Creator of the `lemonade bench` subsystem and multi-model benchmarking enhancements.
- **[@jeremyfowers](https://github.com/jeremyfowers)** — Omni collection orchestration, server-side tool-calling, working groups documentation, and release coordination.
- **[@sawansri](https://github.com/sawansri)** — Model registry additions and Prometheus metrics endpoint review.
- **[@anditherobot](https://github.com/anditherobot)** — Multi-checkpoint download fix, `lemonade list` improvements, and OpenAI extra_models_dir fix.
- **[@Phqen1x](https://github.com/Phqen1x)** — CUDA backend implementation and WSL ROCm support.
- **[@clemperorpenguin](https://github.com/clemperorpenguin)** — systemd RUNTIME_DIRECTORY fallback.
- **[@noamsto](https://github.com/noamsto)** — GGML HIP_PATH env var and cpp-httplib CMake portability.
- **[@Storce](https://github.com/Storce)** — Prometheus metrics endpoint.
- **[@sbates130272](https://github.com/sbates130272)** — Foundational Prometheus work.
- **[@ramkrishna2910](https://github.com/ramkrishna2910)** — Auto-labeling workflow and metrics endpoint review.
- **[@Geramy](https://github.com/Geramy)** — macOS sd-cpp version bump fix.
- **[@julianxhokaxhiu](https://github.com/julianxhokaxhiu)** — WSL ROCm GPU detection.
- **[@siavashhub](https://github.com/siavashhub)** — Docker PATH fix.
- **[@ZaneNi](https://github.com/ZaneNi)** — FLM backend version bump.
- **[@lucifer-vali](https://github.com/lucifer-vali)** — Fedora install guide improvements.
- **[@Copilot](https://github.com/Copilot)** — Marketplace CSS tweak.
- **[@github-actions[bot]](https://github.com/apps/github-actions)** — Automated backend version updates.

---

> **⚠️ Heads up for NVIDIA users:** The CUDA backend download source moved from a third-party repo to `lemonade-sdk/llama.cpp`. If you're on CUDA, test the download path on your system.

> **⚠️ Heads up for systemd users:** The `lemond.service` now uses a `RuntimeDirectory=` fallback. Verify service startup in your deployment before upgrading.

---

**Full changelog:** [v10.6.0...v10.7.0](https://github.com/lemonade-sdk/lemonade/compare/v10.6.0...v10.7.0)

Happy inference! 🍋
