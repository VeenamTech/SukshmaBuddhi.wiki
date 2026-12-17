# SukshmaBuddhi — Benchmarks & Impact

**CPU-only LLM inference for 8GB RAM / 4-core machines**

---

## Hardware Target

| Component | Specification |
|-----------|---------------|
| CPU | AMD Ryzen 7 PRO 5850U — 8 physical / 16 logical cores |
| RAM | 30 GB |
| Governor | `powersave` (~2.4 GHz under load) |
| Thermal state | Saturated ~100°C |
| Storage | NVMe SSD |

---

## Throughput Benchmarks

| Model | Size | RAM Budget | Decode | Prefill | Peak RSS |
|-------|------|-----------|--------|---------|----------|
| Qwen3-8B Q4_K | 4.6 GB | 8 GB | **4.1–4.5 tok/s** | 6.6–7.5 tok/s | 4.1 GB |
| Qwen3-14B Q4_K | 7.9 GB | 8 GB | **2.51 tok/s** | — | ~7.5 GB |
| Qwen3-32B Q4_K | 18 GB | 19 GB (full RAM) | **1.32 tok/s** | 2.16 tok/s | 17.2 GB (56%) |
| Qwen3-32B Q4_K | 18 GB | 16 GB | 0.29 tok/s | 1.25 tok/s | 16.1 GB (52%) |
| Qwen3-32B Q4_K | 18 GB | 8 GB | 0.16 tok/s | 0.27 tok/s | 8.2 GB (27%) |

### Key Insight

Below ~19 GB resident budget, the 32B model is **disk-I/O bound** (0.07–0.29 tok/s). At or above artifact size (~19 GB), it becomes **RAM-bound** (~1.32 tok/s). Graceful degradation as budget shrinks — **no sudden OOM crash**.

---

## Prefix Cache (Repeated Conversations)

| Turn | Prompt | Time |
|------|--------|------|
| 1 (cold) | 877 tokens | 154.2 s |
| 2 (same conversation + 30 tokens) | 907 tokens | 25.3 s |
| 3 (same prompt again) | 877 tokens | **10.9 s** |

**14× faster** on repeated conversations. Answers are identical — not an approximation. The cached prefix stores the model's actual key/value states.

---

## Memory Usage

| Model | Peak RSS | % of 30 GB System RAM |
|-------|----------|----------------------|
| Qwen3-8B Q4_K | 4.1 GB | ~14% |
| Qwen3-14B Q4_K | ~7.5 GB | ~25% |
| Qwen3-32B Q4_K (19 GB budget) | 17.2 GB | 56% |
| Qwen3-32B Q4_K (16 GB budget) | 16.1 GB | 52% |
| Qwen3-32B Q4_K (8 GB budget) | 8.2 GB | 27% |

**OOM Guard**: Server rejects new requests at >90% RAM with **HTTP 507** instead of crashing.

---

## Optimizations Implemented

| Optimization | Impact |
|--------------|--------|
| AVX2 int8 attention kernel (`VPMADDUBSW`) | 1.5× end-to-end on 8B |
| Larger quantization blocks (32→64 values, 4.5 bits/value) | ~10% less weight traffic |
| INT4 KV cache | Halves KV memory (~2× more resident layers) |
| Batched decode | Concurrent requests share weight reads |
| Layer-skipping speculative decoding | Drafts with model's own layers — zero extra RAM |
| Layer streaming (`SUKSHMA_RESIDENT_MB`) | Models >RAM run without crashing |

---

## Resource Controls

```bash
# Limit to 4 CPU cores
SUKSHMA_CPUS=4 sukshmabuddhi server --model model.sbf

# Cap resident RAM (rest streams from disk)
sukshmabuddhi server --model model.sbf --resident-mb 8000

# Both together
SUKSHMA_CPUS=4 sukshmabuddhi server --model model.sbf --resident-mb 12000
```

---

## GGUF vs SBF Comparison (Same Q4_K Weights)

| Model | GGUF tok/s | SBF tok/s | Ratio | Artifact Size |
|-------|-----------|-----------|-------|---------------|
| Qwen3-8B Q4_K | 3.65–3.77 | 3.64–3.82 | ~1.01× | SBF smaller |
| Qwen3-14B Q4_K | 2.08 | 2.13 | 1.02× | SBF smaller |

SBF is at parity with GGUF/llama.cpp (within thermal variance) and the artifact is smaller.

---

## Quick Start

```bash
# Start server
SUKSHMA_CPUS=4 sukshmabuddhi server --bind 0.0.0.0:8080 --model model.sbf --resident-mb 8000

# Use with any OpenAI client
export OPENAI_API_BASE=http://localhost:8080
```

---

## Binaries (v1.0.0)

| File | Format | Size |
|------|--------|------|
| `sukshmabuddhi-1.0.0-amd64` | Linux raw binary | 4.9 MB |
| `sukshmabuddhi_1.0.0_amd64.deb` | Debian package | 1.6 MB |
| `sukshmabuddhi-1.0.0-x86_64-pc-windows-gnu.exe` | Windows 64-bit executable | 5.1 MB |

---

## License

Apache License 2.0

**Repo**: `git.cloudloyalty.in:CloudLoyalty/SukshmaBuddhi.git` (private dev)  
**Public mirror**: `github.com/VeenamTech/SukshmaBuddhi` (release tag `v1.0.0`)
