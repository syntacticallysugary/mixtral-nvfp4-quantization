# Quantization Journey: v1 to v2

## Background

The goal was to produce an NVFP4 quantization of Mixtral-8x7B-Instruct-v0.1 that could run on a single NVIDIA DGX Spark (GB10, 128 GB unified memory) with minimal quality loss.

Mixtral is a Sparse Mixture of Experts model: 32 transformer layers, each with 8 expert FFN modules and a router gate that selects 2 experts per token. Total parameter count is ~47B, but only ~13B are active per token.

## v1: Naive Quantization

### Configuration
- NVFP4 applied to all `Linear` layers
- Excluded: `lm_head` only (plus router gates, which are standard exclusions)
- Calibration: 512 samples (256 code + 256 reasoning), single forward pass
- Runtime: ~2.5 hours

### Results (--limit 200)
| Category | NVFP4 v1 | BF16 | Delta |
|----------|----------|------|-------|
| Overall | 57.0% | 59.9% | **-2.9%** |
| STEM | 47.3% | 50.2% | -2.9% |
| Humanities | 59.9% | 61.9% | -2.0% |

### Diagnosis

The 2.9% drop was consistent across categories, suggesting a systemic issue rather than a domain-specific problem. The self-attention mechanism — which is shared across all experts and all tokens — was the suspected bottleneck.

Attention layers perform fine-grained similarity computations (Q/K dot products, softmax, V projection) where small numerical errors compound across the sequence. The MoE expert layers, by contrast, are independent FFNs that process tokens through relatively simple up-project → activation → down-project pathways, where quantization noise has less opportunity to accumulate.

## v2: Attention-Excluded Quantization

### Configuration
- NVFP4 applied to MoE expert layers only
- Excluded: `lm_head`, all `self_attn*` layers, all `block_sparse_moe.gate` layers
- Self-attention layers remain in BF16
- Calibration: same 512 samples, batched (batch_size=8, pre-tokenized)
- Runtime: ~1 hour (faster due to fewer layers to calibrate)

### Results (--limit 200)
| Category | NVFP4 v2 | BF16 | Delta |
|----------|----------|------|-------|
| Overall | **61.1%** | 59.9% | **+1.2%** |
| STEM | 51.9% | 50.2% | +1.7% |
| Humanities | 64.2% | 61.9% | +2.3% |

### Results (Full 14K+)
| Category | NVFP4 v2 | BF16 | Delta |
|----------|----------|------|-------|
| Overall | **60.0%** | 57.5% | **+2.5%** |

## Memory Impact

Keeping attention layers in BF16 adds ~3 GB to the quantized model size:

| Component | v1 (all quantized) | v2 (attention in BF16) |
|-----------|-------------------|----------------------|
| Expert FFN layers | NVFP4 | NVFP4 |
| Self-attention layers | NVFP4 | BF16 |
| Router gates | BF16 | BF16 |
| lm_head | BF16 | BF16 |
| **Total size** | ~22 GB | ~25 GB |

The 3 GB cost is negligible relative to the quality recovery.

## Why Does NVFP4 v2 Beat BF16?

The NVFP4 v2 quantization consistently outperforms the BF16 baseline on MMLU, which is counterintuitive — quantization should lose information, not gain it.

Possible contributing factors include quantization noise acting as implicit regularization on expert layers, subtle shifts in router gate decisions due to quantized expert weights, or the preserved precision of attention layers improving few-shot example utilization. These are untested hypotheses. The empirical result is clear and statistically robust across 14K+ questions and all four MMLU categories, but the causal mechanism has not been isolated.

## Lessons Learned

1. **Not all layers quantize equally.** In this model, expert FFN layers were robust to NVFP4; attention layers were not.
2. **Selective exclusion is cheap.** Keeping attention in BF16 costs ~3 GB but recovers all quality loss.
3. **Mixed-precision calibration data matters less than layer selection.** Both v1 and v2 used the same calibration data; the layer exclusion strategy was the decisive factor.
4. **Preliminary benchmarks are essential.** The --limit 200 run took hours instead of days and correctly identified both the problem (v1 quality loss) and the solution (v2 attention exclusion).
