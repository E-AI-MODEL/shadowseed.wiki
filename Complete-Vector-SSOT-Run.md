# Complete Vector + SSOT Run

De complete Vector + SSOT-run is niet volledig geslaagd.

## Backend

`chroma`

## Conclusie

Minstens één onderdeel van de keten is niet geslaagd. Controleer het ruwe JSON-resultaat en de workflow logs.

## Kerncijfers

| Onderdeel | Metric | Waarde |
|---|---|---:|
| Vectorstore | passed | False |
| Vectorstore | uncertain matches | 1 |
| Vectorstore | promoted status | ACTIVE |
| Vectorstore | promoted weight | 0.4 |
| Vectorstore | contradicted weight | 0.10000000000000003 |
| SSOT | passed | True |
| SSOT | documents | 1 |
| SSOT | chunks | 4 |
| SSOT | retrieved context hits | 3 |
| SSOT | validations | 1 |
| SSOT | after status | PROMOTED |
| SSOT | after weight | 0.6000000000000001 |
| SSOT | after evidence count | 4 |

## Wat deze complete run bewijst

Deze run bewijst niet dat SSL al op grote kennisbanken robuust is. Hij bewijst wel dat de volledige optionele keten technisch werkt:

```text
weightless seed → vectorstore → onzekerheidsmatch → feedback → Validation Gate
trusted document → SSOT-vectorstore → seed-validatie → Validation Gate → promotie
```

## Grens van de claim

De gekozen backend is een zoekindex. De bron van waarheid blijft `SSLManager.seeds`. Gewicht en promotie worden niet door FAISS, Chroma of memory bepaald, maar door de bestaande SSL-lifecycle.

## Ruwe output

- [Complete Vector SSOT Raw](Complete-Vector-SSOT-Raw)
- [Vectorstore Smoke](Vectorstore-Smoke)
- [SSOT Smoke](SSOT-Smoke)

## Commit

`5fced7a59ccae569389a70ab9215edfefa86e91a`
