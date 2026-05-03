# Full Validation Sweep

## Conclusie

| Onderdeel | Status |
|---|---|
| Core tests and SSL suites | failure |
| Vector and SSOT backends | success |

## Compacte resultaten

### Backendvergelijking

| Backend | Vector smoke | SSOT smoke | hit@k | avg rank | baseline coverage | retrieval coverage | delta |
|---|---:|---:|---:|---:|---:|---:|---:|
| memory | False | True | 1 | 1.062 | 0.000 | 0.317 | 0.317 |
| faiss | False | True | 0.938 | 1.312 | 0.000 | 0.317 | 0.317 |
| chroma | False | True | 1 | 1.062 | 0.000 | 0.317 | 0.317 |

## Interpretatie

De hoogste retrieval→model coverage-delta in deze sweep komt van `memory` met delta `0.317`.

Artifacts blijven beschikbaar als zip. De belangrijkste JSON-resultaten uit de core-suite worden ook naar `results/latest/` in de repo geschreven, zodat je ze direct kunt openen en diffen.

## Grens van de claim

Deze tabel is een compacte run-samenvatting. Gebruik de raw JSON en de losse Wiki-pagina’s voor detailanalyse.

## Commit

`f82cc33150c4bcd8d06ed1b6c4cb1bbb85660c14`
