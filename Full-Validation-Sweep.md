# Full Validation Sweep

## TL;DR

**Groen. Beste backend in deze sweep: `memory` met retrieval→model delta `0.317`.**

| Vraag | Antwoord |
|---|---|
| Werkt de core-suite? | success |
| Werken vector + SSOT backends? | success |
| Beste backend deze run | memory |
| Beste retrieval→model delta | 0.317 |

## Conclusie

| Onderdeel | Status |
|---|---|
| Core tests and SSL suites | success |
| Vector and SSOT backends | success |

## Compacte resultaten

### Core JSON

| Bestand | Belangrijkste summary |
|---|---|
| `ssl45_benefit_suite.json` | suite_version: 4.5-benefit-phase-1, scenario_count: 3, baseline_mean_gap_coverage: 0.000, ssl_mean_gap_coverage: 1.000, coverage_delta: 1.000, promoted_seed_count: 10 |
| `ssl45_false_positive_suite.json` | suite_version: 4.5-negative-controls, scenario_count: 3, candidate_false_positives: 0, promoted_false_positives: 0, candidate_false_positive_rate: 0.000, promoted_false_positive_rate: 0.000 |
| `ssl45_gap_suite.json` | suite_version: 4.5, scenario_count: 3, mean_scenario_score: 2.000, atomische_hits: 10, promoted_hits: 10, scoring_scale: {'0': 'geen relevante gap gevonden', '1': 'richting klopt, maar output is te vaag of te breed', '2': 'atomische en structureel juiste gap gevonden'} |
| `ssl45_model_benefit_suite.json` | suite_version: 4.5-model-benefit-phase-2, backend: fixture, scenario_count: 3, baseline_mean_gap_coverage: 0.000, ssl_mean_gap_coverage: 0.917, coverage_delta: 0.917 |

### Backendvergelijking

| Backend | Vector smoke | SSOT smoke | hit@k | avg rank | baseline coverage | retrieval coverage | delta |
|---|---:|---:|---:|---:|---:|---:|---:|
| memory | False | False | 1 | 1.062 | 0.000 | 0.317 | 0.317 |
| faiss | False | False | 1 | 1.125 | 0.000 | 0.317 | 0.317 |
| chroma | False | True | 1 | 1.062 | 0.000 | 0.317 | 0.317 |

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

`e880cff45f1bea34eb51d9cc2d613126f2fa15aa`
