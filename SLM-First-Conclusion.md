# Eerste conclusie op basis van bestaande SLM-run

**Er is in deze run geen meetbare modelverbetering door SSL gevonden.**

De SSL-conditie scoort niet beter dan baseline op gap coverage. Dit kan liggen aan de detector, de prompts, het gekozen model of de suitegrootte.

## Run

| Veld | Waarde |
|---|---|
| SLM run ID | 25599356782 |
| Backend | hf-transformers:TinyLlama/TinyLlama-1.1B-Chat-v1.0 |
| Commit analyseworkflow | 84033d80dd7edbd0af35f0676049b2f082746652 |

## Kerncijfers

| Metric | Waarde |
|---|---:|
| Gap mean scenario score | 2.0 |
| Gap promoted hits | 10 |
| Promoted false-positive rate | 0.0 |
| Benefit coverage delta | 1.0 |
| Model benefit coverage delta | 0.0 |
| Model unsupported SSL addition rate | 0.0 |
| Mean answer length delta words | -1.6666666666666667 |

## Onderbouwing

- De positieve Gap-Test Suite wordt volledig geraakt.
- De false-positive controls blijven schoon op promoted false positives.
- De benefit-suite laat hogere gap coverage zien na SSL-toevoegingen.

## Grens van de claim

Deze conclusie geldt alleen voor de huidige publicatievorm: regressie, smoke, kleine benchmarks en eventuele aanvullende evidencelagen. Voor een brede algemene claim zijn meer scenario's, meerdere modellen, sterkere open-set review, transfer en bredere menselijke beoordeling nodig.

## Links

- [SLM Model Benefit Analysis](SLM-Model-Benefit-Analysis)
- [Raw model benefit JSON](SLM-Model-Benefit-Raw)
- [SLM Model Benefit](SLM-Model-Benefit)
