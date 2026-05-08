# Nightly Vector Backend Comparison

Niet alle vectorbackends slagen in de complete Vector + SSOT-keten.

Deze pagina vergelijkt `memory`, `faiss` en `chroma` in dezelfde keten:

```text
weightless seed → vectorstore → uncertainty match → feedback → Validation Gate
trusted document → SSOT-vectorstore → seed validation → Validation Gate → promotion
```

## Vergelijking

| Backend | Passed | Vector passed | Uncertain matches | Promoted weight | Contradicted weight | SSOT passed | SSOT chunks | SSOT hits | Validations | SSOT status | SSOT weight | Evidence |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---:|---:|
| memory | False | False | 0 | 0.4 | 0.10000000000000003 | False | 4 | 3 | 1 | ACTIVE | 0.4 | 3 |
| faiss | False | False | 1 | 0.4 | 0.10000000000000003 | True | 4 | 3 | 1 | PROMOTED | 0.6000000000000001 | 4 |
| chroma | False | False | 1 | 0.4 | 0.10000000000000003 | True | 4 | 3 | 1 | PROMOTED | 0.6000000000000001 | 4 |

## Conclusie

De volgende backends vragen aandacht: memory, faiss, chroma.

Controleer de ruwe JSON en de workflowlogs. Een falende backend betekent niet dat SSL faalt, maar dat de gekozen zoekindexadapter of thresholds moeten worden bijgesteld.

## Grens van de claim

Deze vergelijking gebruikt smoke-fixtures. Ze test backend-compatibiliteit en lifecycle-integratie, niet grootschalige retrievalkwaliteit op echte kennisbanken.

## Ruwe output

- [Backend Comparison Raw](Backend-Comparison-Raw)
- [Complete Vector + SSOT Run](Complete-Vector-SSOT-Run)
- [Vectorstore Smoke](Vectorstore-Smoke)
- [SSOT Smoke](SSOT-Smoke)

## Commit

`517597fd00b6b145af9aaedd0918b618cebb1d57`
