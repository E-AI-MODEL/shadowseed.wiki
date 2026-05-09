# Eerste conclusie op basis van bestaande SLM-run

**Er is in deze run geen meetbare modelverbetering door SSL gevonden.**

De SSL-conditie scoort niet beter dan baseline op gap coverage. Dit kan liggen aan de detector, de prompts, het gekozen model of de suitegrootte.

## Run

| Veld | Waarde |
|---|---|
| SLM run ID | 25591478372 |
| Backend | hf-transformers:TinyLlama/TinyLlama-1.1B-Chat-v1.0 |
| Commit analyseworkflow | 7c085807b76e625d3b26d529d7cd2dd2ef47da1a |

## Kerncijfers

| Metric | Waarde |
|---|---:|
| Gap mean scenario score | 2.0 |
| Gap promoted hits | 10 |
| Promoted false-positive rate | 0.0 |
| Benefit coverage delta | 1.0 |
| Model benefit coverage delta | 0.0 |
| Model unsupported SSL addition rate | 0.0 |
| Mean answer length delta words | 18.0 |

## Onderbouwing

- De positieve Gap-Test Suite wordt volledig geraakt.
- De false-positive controls blijven schoon op promoted false positives.
- De benefit-suite laat hogere gap coverage zien na SSL-toevoegingen.
- De SSL-antwoorden zijn langer; daarom moet coverage-winst samen met lengtecorrectie en unsupported additions worden gelezen.

## Grens van de claim

Deze conclusie geldt alleen voor de huidige suite, het gebruikte model en de vastgelegde prompts. Voor een algemene claim zijn meer scenario's, meerdere modellen, sterkere adversarial evaluatie en blind review nodig.

## Links

- [SLM Model Benefit Analysis](SLM-Model-Benefit-Analysis)
- [Raw model benefit JSON](SLM-Model-Benefit-Raw)
- [SLM Model Benefit](SLM-Model-Benefit)
