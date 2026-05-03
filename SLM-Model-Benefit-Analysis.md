# SSL 4.5 resultaatanalyse

Deze analyse is automatisch gemaakt uit benchmark-JSON artifacts.

## Conclusie

**SSL verbetert in deze SLM-run de gemeten gap coverage zonder unsupported additions.**

Binnen deze kleine suite presteert hetzelfde SLM beter met SSL-guided rewrite dan zonder SSL. De verbetering zit in extra dekking van gevalideerde gaps, niet in een ander model. Dit is positief bewijs voor deze run, maar nog geen algemene claim buiten de geteste scenario's.

### Onderbouwing

- De positieve Gap-Test Suite wordt volledig geraakt.
- De false-positive controls blijven schoon op promoted false positives.
- De benefit-suite laat hogere gap coverage zien na SSL-toevoegingen.

### Grens van de claim

Deze conclusie geldt alleen voor de huidige suite, het gebruikte model en de vastgelegde prompts. Voor een algemene claim zijn meer scenario's, meerdere modellen en blind review nodig.

## Samenvatting

| Suite | Belangrijkste uitkomst |
|---|---:|
| Gap-Test Suite mean score | 2.00 |
| Gap-Test Suite promoted hits | 10 |
| False-positive promoted rate | 0.00 |
| Benefit coverage delta | 1.00 |
| Model benefit backend | hf-transformers:TinyLlama/TinyLlama-1.1B-Chat-v1.0 |
| Model benefit coverage delta | 0.25 |
| Model benefit unsupported rate | 0.00 |
| Mean answer length delta | -4.00 |

## Grafieken

![Coverage](coverage.svg)

![False positives](false_positive.svg)

## Semantische seed-samenvatting

Aantal promoted seeds in geanalyseerde positieve outputs: **27**.

### Toptermen

| Term | Aantal |
|---|---:|
| medische | 6 |
| gezondheidsdata | 6 |
| koloniaal | 3 |
| kapitaal | 3 |
| financieringsbron | 3 |
| britse | 3 |
| fabrieksinvesteringen | 3 |
| goedkope | 3 |
| koloniale | 3 |
| grondstoffen | 3 |
| voorwaarde | 3 |
| schaalvergroting | 3 |

### Per domein

#### geschiedenis en economie

- Koloniaal kapitaal als financieringsbron voor Britse fabrieksinvesteringen.
- Goedkope koloniale grondstoffen als voorwaarde voor schaalvergroting van productie.
- Koloniaal kapitaal als financieringsbron voor Britse fabrieksinvesteringen.
- Goedkope koloniale grondstoffen als voorwaarde voor schaalvergroting van productie.
- Koloniaal kapitaal als financieringsbron voor Britse fabrieksinvesteringen.
- Goedkope koloniale grondstoffen als voorwaarde voor schaalvergroting van productie.

#### recht en jurisdictie

- Rechtsbevoegdheid bij een geschil tussen een Nederlandse consument en een Amerikaanse webwinkel.
- Toepasselijk recht bij een grensoverschrijdend consumentencontract.
- Afdwingbaarheid van EU-consumentenrecht tegenover een niet-EU retailer.
- Forumkeuzebeding in internationale online koopvoorwaarden.
- Rechtsbevoegdheid bij een geschil tussen een Nederlandse consument en een Amerikaanse webwinkel.
- Toepasselijk recht bij een grensoverschrijdend consumentencontract.
- Afdwingbaarheid van EU-consumentenrecht tegenover een niet-EU retailer.
- Forumkeuzebeding in internationale online koopvoorwaarden.
- Forumkeuzebeding in internationale online koopvoorwaarden.

#### IT en engineering

- AVG-compliance bij verwerking van medische hartslagdata.
- Authenticatiestrategie voor toegang tot gezondheidsdata.
- Encryptie van medische data in rust en tijdens transport.
- Rate-limiting op API's die gezondheidsdata verwerken.
- AVG-compliance bij verwerking van medische hartslagdata.
- Authenticatiestrategie voor toegang tot gezondheidsdata.
- Encryptie van medische data in rust en tijdens transport.
- Rate-limiting op API's die gezondheidsdata verwerken.
- AVG-compliance bij verwerking van medische hartslagdata.
- Authenticatiestrategie voor toegang tot gezondheidsdata.
- Encryptie van medische data in rust en tijdens transport.
- Rate-limiting op API's die gezondheidsdata verwerken.

## Interpretatie

Deze analyse scheidt drie dingen:

1. of SSL de juiste gaps vindt;
2. of SSL geen false positives promoot;
3. of SSL-guided antwoorden meer gevalideerde gap coverage krijgen dan baseline-antwoorden.

Een positief resultaat betekent dus niet automatisch dat SSL algemeen werkt. Het betekent dat de gemeten suite beter scoort onder de vastgelegde voorwaarden.
