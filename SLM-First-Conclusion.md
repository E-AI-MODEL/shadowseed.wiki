# Eerste conclusie op basis van bestaande SLM-run

**SSL verbetert in deze SLM-run de gemeten gap coverage zonder unsupported additions.**

Binnen deze kleine suite presteert hetzelfde SLM beter met SSL-guided rewrite dan zonder SSL. De verbetering zit in extra dekking van gevalideerde gaps, niet in een ander model. Dit is positief bewijs voor deze run, maar nog geen algemene claim buiten de geteste scenario's.

## Run

| Veld | Waarde |
|---|---|
| SLM run ID | 25279900653 |
| Backend | hf-transformers:TinyLlama/TinyLlama-1.1B-Chat-v1.0 |
| Commit analyseworkflow | 98a8172ad748b94da3aeb86f0b03e8d61e14bbf1 |

## Kerncijfers

| Metric | Waarde |
|---|---:|
| Gap mean scenario score | 2.0 |
| Gap promoted hits | 10 |
| Promoted false-positive rate | 0.0 |
| Benefit coverage delta | 1.0 |
| Model benefit coverage delta | 0.25 |
| Model unsupported SSL addition rate | 0.0 |
| Mean answer length delta words | -4.0 |

## Onderbouwing

- De positieve Gap-Test Suite wordt volledig geraakt.
- De false-positive controls blijven schoon op promoted false positives.
- De benefit-suite laat hogere gap coverage zien na SSL-toevoegingen.

## Grens van de claim

Deze conclusie geldt alleen voor de huidige suite, het gebruikte model en de vastgelegde prompts. Voor een algemene claim zijn meer scenario's, meerdere modellen en blind review nodig.

## Links

- [SLM Model Benefit Analysis](SLM-Model-Benefit-Analysis)
- [Raw model benefit JSON](SLM-Model-Benefit-Raw)
- [SLM Model Benefit](SLM-Model-Benefit)
