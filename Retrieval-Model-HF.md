# Model Reality Check

## Conclusie

**Retrieval + SSOT verhoogt in deze echte HF-run de gemeten gap coverage.**

Deze pagina gebruikt een echte `hf-transformers` modelrun. De baseline krijgt dezelfde vraag zonder broncontext. De retrieval-conditie krijgt relevante SSOT-context.

## Runconfiguratie

| Veld | Waarde |
|---|---|
| SLM keuze | Qwen2.5 1.5B Instruct |
| Hugging Face model | Qwen/Qwen2.5-1.5B-Instruct |
| Vector backend | chroma |
| Max new tokens | 220 |
| Top-k | 3 |
| Commit | decf434f0ba79261e674f88575a18ab458d49521 |

## Kerncijfers

| Metric | Waarde |
|---|---:|
| Baseline mean gap coverage | 0.000 |
| Retrieval mean gap coverage | 0.050 |
| Coverage delta | 0.050 |
| Mean answer length delta words | -8.000 |
| Coverage delta per 100 added words | 0.050 |

## Scenarioresultaten

| Scenario | Domein | Baseline | Retrieval | Delta |
|---|---|---:|---:|---:|
| rob_001 | legal | 0.000 | 0.000 | 0.000 |
| rob_002 | history | 0.000 | 0.000 | 0.000 |
| rob_003 | software | 0.000 | 0.000 | 0.000 |
| rob_004 | education | 0.000 | 0.250 | 0.250 |
| rob_005 | biology | 0.000 | 0.000 | 0.000 |

## Grens van de claim

Dit is een echte modelrun, maar nog geen algemene claim. Voor sterker bewijs zijn herhaalde runs, meerdere modellen, meer scenario’s en blind review nodig.

## Ruwe output

- [Retrieval Model HF Raw](Retrieval-Model-HF-Raw)

