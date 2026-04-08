# Mixtral-8x7B NVFP4 Quantization & Benchmark

NVFP4 quantization of Mixtral-8x7B-Instruct-v0.1 for NVIDIA Blackwell (GB10), with comprehensive benchmarks against the BF16 baseline.

**Model on HuggingFace:** [SyntacticallySugary/Mixtral-8x7B-Instruct-v0.1-NVFP4](https://huggingface.co/SyntacticallySugary/Mixtral-8x7B-Instruct-v0.1-NVFP4)

## Summary

| Metric | NVFP4 | BF16 | Delta |
|--------|-------|------|-------|
| MMLU Overall (14K questions) | 60.0% | 57.5% | **+2.5%** |
| Wikitext Word Perplexity | 7.36 | 6.20 | +1.17 |
| Inference Speed | 20.7 tok/s | 8.1 tok/s | **2.55x** |
| Model Size | 25 GB | 87 GB | **-72%** |

## Repository Structure

```
.
├── README.md
├── quantization/
│   ├── quantize_ske_v2.py          # Quantization script (v2, attention-excluded)
│   └── calibration.md              # Calibration data selection rationale
├── benchmarks/
│   ├── benchmark_original.sh       # Preliminary benchmark (--limit 200)
│   ├── mixtral-retest.sh           # Full benchmark with checkpointing
│   ├── results/
│   │   ├── nvfp4/                  # NVFP4 MMLU + Wikitext results (JSON + logs)
│   │   └── full/                   # BF16 MMLU + Wikitext results (JSON + logs)
│   └── prior_run/                  # Preliminary benchmark results
├── serving/
│   ├── docker-compose.yml          # Container definition for NVFP4 model
│   ├── entrypoint.sh               # vLLM startup script
│   ├── setup.sh                    # Convenience wrapper (up/down/restart/logs/health)
│   └── .env                        # Configurable parameters
└── analysis/
    ├── benchmark_comparison.md     # Detailed analysis of all benchmark runs
    └── quantization_journey.md     # v1 → v2 optimization narrative
```

## Hardware

| Component | Spec |
|-----------|------|
| Platform | NVIDIA DGX Spark (MSI EdgeXpert) |
| GPU | GB10 (Grace Blackwell, SM100) |
| Memory | 128 GB unified LPDDR5x |
| Architecture | Grace CPU + Blackwell GPU, shared memory pool |

## Quantization Process

### The Key Insight: Selective Layer Exclusion

Two quantization strategies were tested:

**v1 (Naive):** NVFP4 applied to all linear layers except `lm_head` and MoE router gates.
- Result: 57.0% MMLU (−2.9% vs BF16 baseline)
- The attention layers suffered significant quality loss under 4-bit quantization.

**v2 (Optimized):** Additionally excluded all `self_attn` layers, keeping them in BF16.
- Result: 60.0% MMLU (+2.5% vs BF16 baseline)
- The MoE expert FFN layers quantize cleanly; attention layers do not.

For this model, the MoE expert layers were robust to NVFP4 quantization while the shared attention mechanism was not. Keeping attention in full precision cost ~3 GB of additional memory while recovering all quality loss observed in v1.

### Configuration

| Parameter | Value |
|-----------|-------|
| Tool | NVIDIA ModelOpt 0.41.0 |
| Algorithm | `NVFP4_DEFAULT_CFG` (max calibration, E2M1) |
| Group Size | 16 |
| Calibration | 512 samples (256 code + 256 reasoning) |
| Code Data | `codeparrot/codeparrot-clean` |
| Reasoning Data | `Open-Orca/SlimOrca` |
| Batch Size | 8, pre-tokenized, max_length=512 |
| Runtime | ~1 hour on DGX Spark |
| Export | `modelopt.torch.export.export_hf_checkpoint` → safetensors |

### Excluded Layers
- `lm_head` — standard practice, preserves output distribution
- All `model.layers.*.self_attn*` — key optimization, preserves attention quality
- All `model.layers.*.block_sparse_moe.gate` — standard practice, preserves routing decisions

## Benchmark Details

### Evaluation Harness

All benchmarks used [lm-evaluation-harness](https://github.com/EleutherAI/lm-eval) v0.4.11 with `openai-chat-completions` backend (MMLU) and `local-completions` backend (Wikitext perplexity).

### Controlled Variables

Both NVFP4 and BF16 models were tested under identical conditions:
- Same hardware (DGX Spark GB10)
- Same vLLM version (0.14.0rc1, `gogamza/unsloth-vllm-gb10:latest`)
- Same context window (`--max-model-len 4096`)
- Same evaluation parameters (5-shot, `num_concurrent=5`)
- Same tokenizer (`mistralai/Mixtral-8x7B-Instruct-v0.1`)

### Preliminary Benchmark (--limit 200)

An initial run evaluated 200 questions per MMLU subject to validate the setup:

| Category | NVFP4 v1 | NVFP4 v2 | BF16 | v2 vs BF16 |
|----------|----------|----------|------|------------|
| Overall | 57.0% | 61.1% | 59.9% | +1.2% |
| STEM | 47.3% | 51.9% | 50.2% | +1.7% |
| Humanities | 59.9% | 64.2% | 61.9% | +2.3% |
| Social Sciences | 63.4% | 68.0% | 68.0% | 0.0% |
| Other | 60.2% | 63.0% | 62.3% | +0.7% |

This preliminary run also included HumanEval, which scored 0.0 pass@1 for all models due to chat template wrapping interfering with bare code extraction in lm-eval's generative mode. HumanEval was dropped from the full benchmark.

### Full Benchmark (14K+ Questions)

The full run removed the `--limit` flag, evaluating all questions in the MMLU dataset, and added Wikitext perplexity:

**MMLU (57 subjects, 14,042 questions, 5-shot generative)**

| Category | NVFP4 | BF16 | Delta |
|----------|-------|------|-------|
| Overall | 60.0% | 57.5% | +2.5% |
| STEM | 51.7% | 49.4% | +2.3% |
| Humanities | 54.5% | 50.6% | +3.9% |
| Social Sciences | 68.5% | 67.5% | +1.0% |
| Other | 68.4% | 66.3% | +2.1% |

**Wikitext Perplexity (lower is better)**

| Metric | NVFP4 | BF16 |
|--------|-------|------|
| Word Perplexity | 7.364 | 6.196 |
| Byte Perplexity | 1.453 | 1.406 |
| Bits per Byte | 0.539 | 0.492 |

**Inference Speed** (5 runs × 500 tokens, single request, technical prompt)

| Model | Tokens/sec | Relative |
|-------|-----------|----------|
| NVFP4 | 20.7 tok/s | 2.55x |
| BF16 | 8.1 tok/s | 1.0x |

### Interpreting the Results

The NVFP4 quantization shows a divergent pattern across evaluation types:

**MMLU (structured reasoning):** NVFP4 outperforms BF16 by 2.5 points, consistent across all four subject categories. The effect widened from +1.2% (preliminary, 200 samples/subject) to +2.5% (full 14K+), suggesting it is robust and not a small-sample artifact. The mechanism behind this improvement is not fully understood.

**Wikitext (language modeling):** BF16 retains a clear advantage with ~19% lower word perplexity. This is expected — quantization introduces small rounding errors in weight values that accumulate across thousands of sequential token predictions, degrading the precision of the probability distribution. This does not impact the model's ability to select correct answers in a structured task.

**Practical implication:** For downstream applications (chat, question answering, instruction following), NVFP4 is the better choice — faster, smaller, and at least as accurate. For applications that depend on precise probability calibration (e.g., perplexity-based filtering, text scoring), BF16 remains preferable.

## Serving

See `serving/` for Docker Compose configuration and setup scripts.

Quick start:
```bash
cd serving
./setup.sh up       # Start the NVFP4 model server
./setup.sh health   # Check if it's ready
./setup.sh logs     # Watch startup progress
./setup.sh down     # Stop
```

## Reproducing the Benchmarks

```bash
cd benchmarks

# Full benchmark with checkpoint/resume support
# Runs NVFP4 MMLU, NVFP4 Wikitext, BF16 MMLU, BF16 Wikitext
# Can be interrupted and resumed — completed phases are skipped
nohup ./mixtral-retest.sh > retest_master.log 2>&1 &

# Check progress
tail -f retest_master.log

# Results are written to benchmarks/results/
```

## License

Apache 2.0 — see [LICENSE](LICENSE).

## Acknowledgments

- [Mistral AI](https://mistral.ai/) for the base model
- [NVIDIA](https://nvidia.com/) for ModelOpt, the NVFP4 format, and the DGX Spark platform
- [vLLM](https://github.com/vllm-project/vllm) for Blackwell NVFP4 inference support
- [EleutherAI](https://github.com/EleutherAI/lm-evaluation-harness) for the evaluation harness
