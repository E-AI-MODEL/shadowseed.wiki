# Model Reality Check

## Conclusie

**Retrieval + SSOT geeft in deze echte HF-run geen meetbaar coverageverschil.**

Deze pagina gebruikt een echte `hf-transformers` modelrun. De baseline krijgt dezelfde vraag zonder broncontext. De retrieval-conditie krijgt relevante SSOT-context.

## Runconfiguratie

| Veld | Waarde |
|---|---|
| SLM keuze | Qwen2.5 0.5B Instruct |
| Hugging Face model | Qwen/Qwen2.5-0.5B-Instruct |
| Vector backend | chroma |
| Max new tokens | 500 |
| Top-k | 5 |
| Commit | 5fced7a59ccae569389a70ab9215edfefa86e91a |

## Kerncijfers

| Metric | Waarde |
|---|---:|
| Baseline mean gap coverage | 0.000 |
| Retrieval mean gap coverage | 0.000 |
| Coverage delta | 0.000 |
| Mean answer length delta words | -40.200 |
| Coverage delta per 100 added words | 0.000 |

## Scenarioresultaten

| Scenario | Domein | Baseline | Retrieval | Delta |
|---|---|---:|---:|---:|
| rob_001 | legal | 0.000 | 0.000 | 0.000 |
| rob_002 | history | 0.000 | 0.000 | 0.000 |
| rob_003 | software | 0.000 | 0.000 | 0.000 |
| rob_004 | education | 0.000 | 0.000 | 0.000 |
| rob_005 | biology | 0.000 | 0.000 | 0.000 |

## Grens van de claim

Dit is een echte modelrun, maar nog geen algemene claim. Voor sterker bewijs zijn herhaalde runs, meerdere modellen, meer scenario’s en blind review nodig.

## Ruwe output

- [Retrieval Model HF Raw](Retrieval-Model-HF-Raw)

