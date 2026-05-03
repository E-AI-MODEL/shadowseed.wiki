# Retrieval → Model Impact: HF Run

## Conclusie

**Retrieval + SSOT geeft in deze echte HF-run geen meetbaar coverageverschil.**

Deze pagina gebruikt een echte `hf-transformers` modelrun. Daardoor is dit sterker bewijs dan de fixture-run, maar nog steeds beperkt tot deze suite, dit model en deze prompts.

## Runconfiguratie

| Veld | Waarde |
|---|---|
| Vector backend | faiss |
| Model | TinyLlama/TinyLlama-1.1B-Chat-v1.0 |
| Max new tokens | 220 |
| Top-k | 3 |
| Commit | e61a16903e3ebb3f80e69b2adeddbe469eba0e4f |

## Kerncijfers

| Metric | Waarde |
|---|---:|
| Baseline mean gap coverage | 0.000 |
| Retrieval mean gap coverage | 0.000 |
| Coverage delta | 0.000 |
| Mean answer length delta words | -23.000 |
| Coverage delta per 100 added words | 0.000 |

## Scenarioresultaten

| Scenario | Domein | Baseline | Retrieval | Delta |
|---|---|---:|---:|---:|
| rob_001 | legal | 0.000 | 0.000 | 0.000 |
| rob_002 | history | 0.000 | 0.000 | 0.000 |
| rob_003 | software | 0.000 | 0.000 | 0.000 |
| rob_004 | education | 0.000 | 0.000 | 0.000 |
| rob_005 | biology | 0.000 | 0.000 | 0.000 |

## Interpretatie

Deze run test of opgehaalde SSOT-context de output van hetzelfde model inhoudelijk completer maakt. De baseline krijgt dezelfde vraag zonder broncontext. De retrieval-conditie krijgt relevante chunks uit de gekozen vectorstore.

## Grens van de claim

Dit is een echte modelrun, maar nog geen algemene claim. Voor paper-level bewijs zijn herhaalde runs, meer scenario’s, meerdere modellen en blind review nodig. Een positief resultaat ondersteunt alleen deze combinatie van model, vectorbackend, dataset en prompts.

## Ruwe output

- [Retrieval Model HF Raw](Retrieval-Model-HF-Raw)

