# Model Reality Check

## Conclusie

**Retrieval + SSOT verhoogt in deze echte HF-run de gemeten gap coverage.**

Deze pagina gebruikt een echte `hf-transformers` modelrun. De baseline krijgt dezelfde vraag zonder broncontext. De retrieval-conditie krijgt relevante SSOT-context.

## Runconfiguratie

| Veld | Waarde |
|---|---|
| SLM keuze | TinyLlama 1.1B Chat |
| Hugging Face model | TinyLlama/TinyLlama-1.1B-Chat-v1.0 |
| Vector backend | faiss |
| Max new tokens | 220 |
| Top-k | 3 |
| Commit | 9ba68fc0b341c009cffe98eb23798a6c39c83429 |

## Kerncijfers

| Metric | Waarde |
|---|---:|
| Baseline mean gap coverage | 0.000 |
| Retrieval mean gap coverage | 0.100 |
| Coverage delta | 0.100 |
| Mean answer length delta words | -31.400 |
| Coverage delta per 100 added words | 0.100 |

## Scenarioresultaten

| Scenario | Domein | Baseline | Retrieval | Delta |
|---|---|---:|---:|---:|
| rob_001 | legal | 0.000 | 0.000 | 0.000 |
| rob_002 | history | 0.000 | 0.000 | 0.000 |
| rob_003 | software | 0.000 | 0.000 | 0.000 |
| rob_004 | education | 0.000 | 0.500 | 0.500 |
| rob_005 | biology | 0.000 | 0.000 | 0.000 |

## Grens van de claim

Dit is een echte modelrun, maar nog geen algemene claim. Voor sterker bewijs zijn herhaalde runs, meerdere modellen, meer scenario’s en blind review nodig.

## Ruwe output

- [Retrieval Model HF Raw](Retrieval-Model-HF-Raw)

