# SSL 4.5 resultaatanalyse

Deze analyse is automatisch gemaakt uit benchmark-JSON artifacts.

Publicatiemodus: **workflow snapshot**.

## Wat bekijk je nu?

Deze publicatie combineert, voor zover aanwezig:

- regressie-uitvoer
- technische en methodologische smoke-tests
- kleine benchmarklagen
- aanvullende evidencelagen zoals open-set review, adversarial Gate en probe utility

Lees aanvullende evidencelagen als extra inhoudelijk signaal, niet als volledige eindvalidatie.

## Conclusie

**SSL verbetert in deze modelrun de gemeten gap coverage zonder unsupported additions.**

Binnen deze kleine suite presteert hetzelfde model beter met SSL-guided rewrite dan zonder SSL. Dit is positief bewijs voor deze run, maar geen brede claim buiten de geteste scenario's.

### Onderbouwing

- De positieve Gap-Test Suite wordt volledig geraakt.
- De false-positive controls blijven schoon op promoted false positives.
- De benefit-suite laat hogere gap coverage zien na SSL-toevoegingen.

### Grens van de claim

Deze conclusie geldt alleen voor de huidige publicatievorm: regressie, smoke, kleine benchmarks en eventuele aanvullende evidencelagen. Voor een brede algemene claim zijn meer scenario's, meerdere modellen, sterkere open-set review, transfer en bredere menselijke beoordeling nodig.

## Samenvatting

| Suite | Belangrijkste uitkomst |
|---|---:|
| Gap Finder mean score | 2.00 |
| Gap Finder promoted hits | 10 |
| False-positive promoted rate | 0.00 |
| Open-set seed acceptance rate | n/a |
| Open-set unanimous verdict rate | n/a |
| Open-set pairwise agreement rate | n/a |
| Adversarial Gate current FP rate | n/a |
| Adversarial Gate trace-only FP rate | n/a |
| Adversarial Gate reduction vs trace-only | n/a |
| Antwoordwinst coverage delta | 1.00 |
| Model smoke backend | hf-transformers:microsoft/Phi-3.5-mini-instruct |
| Model smoke coverage delta | 0.17 |
| Model smoke unsupported rate | 0.00 |
| Blinde smoke coverage delta | n/a |
| Blinde smoke false positives | n/a |
| Mean answer length delta | -2.67 |

## Grafieken

![Coverage](coverage.svg)

![False positives](false_positive.svg)

## Herhalingstest

Geen turn-matrix artifact gevonden.

## Semantische seed-samenvatting

Aantal promoted seed-vermeldingen in geanalyseerde positieve outputs: **27**.

Let op: dit zijn vermeldingen, geen unieke seeds. Dezelfde seed kan in meerdere suites terugkomen.

### Toptermen

| Term | Aantal |
|---|---:|
| medische | 6 |
| gezondheidsdata | 5 |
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
- Toepasselijk recht bij een grensoverschrijdend consumentencontract.
- Afdwingbaarheid van EU-consumentenrecht tegenover een niet-EU retailer.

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
- Encryptie van medische data in rust en tijdens transport.
- Rate-limiting op API's die gezondheidsdata verwerken.

## Interpretatie

Lees deze analyse in lagen:

1. werkt de basis nog;
2. zie je winst op kleine benchmarks;
3. zie je aanvullende evidencelagen buiten alleen smoke en scenario-suites;
4. blijft de claimgrens expliciet genoeg.
