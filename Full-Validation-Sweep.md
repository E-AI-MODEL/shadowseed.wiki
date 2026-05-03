# Full Validation Sweep

## TL;DR

**Niet groen. Kijk eerst naar de jobstatussen hieronder en daarna naar de raw artifacts.**

| Vraag | Antwoord |
|---|---|
| Werkt de core-suite? | failure |
| Werken vector + SSOT backends? | success |
| Beste backend deze run | memory |
| Beste retrieval→model delta | 0.317 |

## Conclusie

| Onderdeel | Status |
|---|---|
| Core tests and SSL suites | failure |
| Vector and SSOT backends | success |

## Compacte resultaten

### Backendvergelijking

| Backend | Vector smoke | SSOT smoke | hit@k | avg rank | baseline coverage | retrieval coverage | delta |
|---|---:|---:|---:|---:|---:|---:|---:|
| memory | False | True | 0.938 | 1.312 | 0.000 | 0.317 | 0.317 |
| faiss | False | False | 1 | 1.125 | 0.000 | 0.317 | 0.317 |
| chroma | False | True | 1 | 1.312 | 0.000 | 0.317 | 0.317 |

## Interpretatie

De hoogste retrieval→model coverage-delta in deze sweep komt van `memory` met delta `0.317`.

Artifacts blijven beschikbaar als zip. De belangrijkste JSON-resultaten uit de core-suite worden ook naar `results/latest/` in de repo geschreven, zodat je ze direct kunt openen en diffen.

## Waar kijk je bij fouten?

- Rood bij core: begin bij `python -m pytest -q` en de core artifact.
- Rood bij vector/SSOT: kijk naar de backend-job (`memory`, `faiss` of `chroma`).
- Lage delta maar groene jobs: geen buildprobleem, maar een inhoudelijk benchmarksignaal.

## Grens van de claim

Deze tabel is een compacte run-samenvatting. Gebruik de raw JSON en de losse Wiki-pagina’s voor detailanalyse.

## Commit

`4a02011d48534b21dc8887baac201d26551f66cd`
