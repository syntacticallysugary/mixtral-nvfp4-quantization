# Benchmark Comparison: NVFP4 vs BF16

## Test Matrix

| Run | Model | MMLU Limit | Context | Wikitext | Date |
|-----|-------|-----------|---------|----------|------|
| Preliminary | NVFP4 v1 | 200/subject | 32768 | No | 2026-03-11 |
| Preliminary | NVFP4 v2 | 200/subject | 32768 | No | 2026-03-11 |
| Preliminary | BF16 | 200/subject | 32768 | No | 2026-03-12 |
| Full | NVFP4 v2 | None (14K+) | 4096 | Yes | 2026-04-07 |
| Full | BF16 | None (14K+) | 4096 | Yes | 2026-04-06 |

## Full MMLU Results — All 57 Subjects

| Subject | NVFP4 | BF16 | Delta |
|---------|-------|------|-------|
| abstract_algebra | 0.370 | 0.330 | +0.040 |
| anatomy | 0.630 | 0.548 | +0.081 |
| astronomy | 0.750 | 0.730 | +0.020 |
| business_ethics | 0.630 | 0.630 | 0.000 |
| clinical_knowledge | 0.675 | 0.691 | -0.015 |
| college_biology | 0.771 | 0.694 | +0.076 |
| college_chemistry | 0.530 | 0.490 | +0.040 |
| college_computer_science | 0.480 | 0.450 | +0.030 |
| college_mathematics | 0.380 | 0.310 | +0.070 |
| college_medicine | 0.526 | 0.532 | -0.006 |
| college_physics | 0.392 | 0.304 | +0.088 |
| computer_security | 0.650 | 0.620 | +0.030 |
| conceptual_physics | 0.626 | 0.626 | 0.000 |
| econometrics | 0.509 | 0.535 | -0.026 |
| electrical_engineering | 0.621 | 0.572 | +0.048 |
| elementary_mathematics | 0.349 | 0.341 | +0.008 |
| formal_logic | 0.452 | 0.310 | +0.143 |
| global_facts | 0.320 | 0.310 | +0.010 |
| high_school_biology | 0.700 | 0.652 | +0.048 |
| high_school_chemistry | 0.547 | 0.552 | -0.005 |
| high_school_computer_science | 0.530 | 0.450 | +0.080 |
| high_school_european_history | 0.697 | 0.709 | -0.012 |
| high_school_geography | 0.722 | 0.662 | +0.061 |
| high_school_government_and_politics | 0.891 | 0.891 | 0.000 |
| high_school_macroeconomics | 0.469 | 0.467 | +0.003 |
| high_school_mathematics | 0.322 | 0.315 | +0.008 |
| high_school_microeconomics | 0.702 | 0.622 | +0.080 |
| high_school_physics | 0.358 | 0.444 | -0.086 |
| high_school_psychology | 0.793 | 0.815 | -0.022 |
| high_school_statistics | 0.431 | 0.444 | -0.014 |
| high_school_us_history | 0.716 | 0.676 | +0.039 |
| high_school_world_history | 0.747 | 0.688 | +0.059 |
| human_aging | 0.717 | 0.673 | +0.045 |
| human_sexuality | 0.664 | 0.672 | -0.008 |
| international_law | 0.752 | 0.744 | +0.008 |
| jurisprudence | 0.769 | 0.759 | +0.009 |
| logical_fallacies | 0.693 | 0.632 | +0.061 |
| machine_learning | 0.491 | 0.500 | -0.009 |
| management | 0.786 | 0.825 | -0.039 |
| marketing | 0.868 | 0.846 | +0.021 |
| medical_genetics | 0.620 | 0.640 | -0.020 |
| miscellaneous | 0.811 | 0.811 | 0.000 |
| moral_disputes | 0.763 | 0.766 | -0.003 |
| moral_scenarios | 0.427 | 0.416 | +0.011 |
| nutrition | 0.712 | 0.703 | +0.010 |
| philosophy | 0.740 | 0.711 | +0.029 |
| prehistory | 0.698 | 0.685 | +0.012 |
| professional_accounting | 0.504 | 0.489 | +0.014 |
| professional_law | 0.349 | 0.275 | +0.074 |
| professional_medicine | 0.647 | 0.485 | +0.162 |
| professional_psychology | 0.647 | 0.634 | +0.013 |
| public_relations | 0.618 | 0.591 | +0.027 |
| security_studies | 0.592 | 0.584 | +0.008 |
| sociology | 0.861 | 0.856 | +0.005 |
| us_foreign_policy | 0.840 | 0.830 | +0.010 |
| virology | 0.494 | 0.446 | +0.048 |
| world_religions | 0.836 | 0.854 | -0.018 |

### Distribution

- NVFP4 wins: 40 subjects
- BF16 wins: 14 subjects
- Tied: 3 subjects

Largest NVFP4 advantage: professional_medicine (+16.2%), formal_logic (+14.3%)
Largest BF16 advantage: high_school_physics (-8.6%), management (-3.9%)

## Notes on Context Window

The preliminary benchmark used the default context window (32768 tokens for NVFP4, same for BF16). The full benchmark controlled this variable by setting both models to 4096 tokens. The NVFP4 advantage was consistent across both settings:

- Preliminary (32768 ctx): +1.2% overall
- Full (4096 ctx): +2.5% overall

The context window does not appear to be a confounding variable.
