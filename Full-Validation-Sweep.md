# Full Validation Sweep

## TL;DR

**Niet groen. Kijk eerst naar de jobstatussen hieronder en daarna naar de raw artifacts.**

| Vraag | Antwoord |
|---|---|
| Werkt de core-suite? | success |
| Werken vector + SSOT backends? | failure |
| Beste backend deze run | memory |
| Beste retrieval→model delta | 0.317 |

## Conclusie

| Onderdeel | Status |
|---|---|
| Core tests and SSL suites | success |
| Vector and SSOT backends | failure |

## Compacte resultaten

### Core JSON

| Bestand | Belangrijkste summary |
|---|---|
| `adversarial_gate_benchmark.json` | suite_version: adversarial-gate-0.2, scenario_count: 10, candidate_count: 21, trace_only_promoted_count: 21, trace_without_contradiction_promoted_count: 12, gate_promoted_count: 3 |
| `probe_feedback_behavior_suite.json` | suite_version: probe-feedback-behavior-0.1, scenario_count: 10, correct_outcome_count: 10, correct_outcome_rate: 1.000, per_category: {'strengthen': {'total': 1, 'correct': 1}, 'weaken': {'total': 1, 'correct': 1}, 'clamp_upper': {'total': 1, 'correct': 1}, 'clamp_lower': {'total': 1, 'correct': 1}, 'demotion': {'total': 1, 'correct': 1}, 'status_block': {'total': 2, 'correct': 2}, 'neutral': {'total': 1, 'correct': 1}, 'promotion_block': {'total': 1, 'correct': 1}, 'mixed': {'total': 1, 'correct': 1}}, passed: True |
| `ssl45_benefit_suite.json` | suite_version: 4.5-benefit-phase-1, scenario_count: 3, baseline_mean_gap_coverage: 0.000, ssl_mean_gap_coverage: 1.000, coverage_delta: 1.000, coverage_delta_raw: 1.000 |
| `ssl45_false_positive_suite.json` | suite_version: 4.5-negative-controls, scenario_count: 3, candidate_false_positives: 0, promoted_false_positives: 0, candidate_false_positive_rate: 0.000, promoted_false_positive_rate: 0.000 |
| `ssl45_gap_suite.json` | suite_version: 4.5, scenario_count: 3, mean_scenario_score: 2.000, atomische_hits: 10, promoted_hits: 10, scoring_scale: {'0': 'geen relevante gap gevonden', '1': 'richting klopt, maar output is te vaag of te breed', '2': 'atomische en structureel juiste gap gevonden'} |
| `ssl45_model_benefit_suite.json` | suite_version: 4.5-model-benefit-phase-2, backend: fixture, scenario_count: 3, baseline_mean_gap_coverage: 0.000, ssl_mean_gap_coverage: 0.917, coverage_delta: 0.917 |
| `ssl45_probe_utility_suite.json` | suite_version: 4.5-probe-utility-0.1, scenario_count: 3, mean_follow_up_delta: 3.000, mean_retrieval_delta: 3.500, mean_dialectic_delta: 2.167, overall_probe_utility_delta: 2.889 |

### Backendvergelijking

| Backend | Vector smoke | SSOT smoke | hit@k | avg rank | baseline coverage | retrieval coverage | delta |
|---|---:|---:|---:|---:|---:|---:|---:|
| memory | False | True | 1 | 1.312 | 0.000 | 0.317 | 0.317 |
| faiss | False | True | 1 | 1.312 | 0.000 | 0.317 | 0.317 |
| chroma | n/a | n/a | n/a | n/a | n/a | n/a | n/a |

## Interpretatie

De hoogste retrieval→model coverage-delta in deze sweep komt van `memory` met delta `0.317`.

Artifacts blijven beschikbaar als zip. Gebruik de `full-sweep-core` en backend-artifacts voor detailanalyse; de standaard publish-route blijft de enige bron voor `results/latest` op Wiki en Pages.

## Waar kijk je bij fouten?

- Rood bij core: begin bij `python -m pytest -q` en de core artifact.
- Rood bij vector/SSOT: kijk naar de backend-job (`memory`, `faiss` of `chroma`).
- Lage delta maar groene jobs: geen buildprobleem, maar een inhoudelijk benchmarksignaal.

## Grens van de claim

Deze tabel is een compacte run-samenvatting. Gebruik de raw JSON en de losse Wiki-pagina’s voor detailanalyse.

## Commit

`ec3d9922540f83689b145e08455f9899236f7f1c`
