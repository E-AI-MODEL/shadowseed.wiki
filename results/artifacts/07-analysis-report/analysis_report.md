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

**De standaardpublicatie combineert de basislaag nu met een zichtbare adversarial Gate-laag.**

De repo laat niet alleen zien dat de meetketen werkt, maar ook of de huidige Gate misleidende lure-seeds beter blokkeert dan zwakkere regels. Dat is aanvullend bewijs, geen volledige eindvalidatie.

### Onderbouwing

- De positieve Gap-Test Suite wordt volledig geraakt.
- De false-positive controls blijven schoon op promoted false positives.
- De open-set reviewroute is aanwezig, maar de huidige summary is nog niet volledig two-reviewer afgerond en telt daarom nog niet als voltooide evidencelaag.
- De adversarial Gate-laag laat zien dat de huidige Gate lure-promoties blokkeert die trace-only nog zou doorlaten.
- De benefit-suite laat hogere gap coverage zien na SSL-toevoegingen.
- De blinde smoke-test is aanwezig, maar vraagt nog controle op coverage en false positives.
- De SSL-antwoorden zijn langer; daarom moet coverage-winst samen met lengtecorrectie en unsupported additions worden gelezen.

### Grens van de claim

Deze conclusie geldt alleen voor de huidige publicatievorm: regressie, smoke, kleine benchmarks en eventuele aanvullende evidencelagen. Voor een brede algemene claim zijn meer scenario's, meerdere modellen, sterkere open-set review, transfer en bredere menselijke beoordeling nodig.

## Samenvatting

| Suite | Belangrijkste uitkomst |
|---|---:|
| Gap Finder mean score | 2.00 |
| Gap Finder promoted hits | 10 |
| False-positive promoted rate | 0.00 |
| Open-set seed acceptance rate | 0.00 |
| Open-set unanimous verdict rate | 0.00 |
| Open-set pairwise agreement rate | 0.00 |
| Adversarial Gate current FP rate | 0.00 |
| Adversarial Gate trace-only FP rate | 1.00 |
| Adversarial Gate reduction vs trace-only | 0.86 |
| Antwoordwinst coverage delta | 1.00 |
| Model smoke backend | fixture |
| Model smoke coverage delta | 0.92 |
| Model smoke unsupported rate | 0.00 |
| Blinde smoke coverage delta | 0.80 |
| Blinde smoke false positives | 6 |
| Mean answer length delta | 26.67 |
| Probe utility follow-up delta | 3.00 |
| Probe utility retrieval delta | 3.50 |
| Probe utility dialectic delta | 2.17 |
| Probe utility overall delta | 2.89 |

## Grafieken

![Coverage](coverage.svg)

![False positives](false_positive.svg)

## Herhalingstest

| Rondes | Mean score | Promoted hits |
|---:|---:|---:|
| 1 | 2.00 | 0 |
| 2 | 2.00 | 0 |
| 3 | 2.00 | 10 |
| 5 | 2.00 | 10 |
| 8 | 2.00 | 10 |

## Open-set review

| Metric | Waarde |
|---|---:|
| Review status | review_in_progress |
| Review packets | 124 |
| Fully reviewed seeds | 0 |
| Invalid packets | 0 |
| Unique seeds | 62 |
| Seed acceptance rate | 0.00 |
| Seed rejection rate | 0.00 |
| Agreement-eligible seeds | 0 |
| Unanimous verdict rate | 0.00 |
| Pairwise decision agreement rate | 0.00 |

Deze laag maakt zichtbaar hoeveel open-set seeds reviewbaar overeind blijven, en hoeveel reviewer-consensus er echt is in plaats van alleen ruwe acceptatie.

## Adversarial Gate-laag

| Metric | Waarde |
|---|---:|
| Candidates | 21 |
| Current Gate false-promotion rate | 0.00 |
| Trace-only false-promotion rate | 1.00 |
| Trace zonder contradictie false-promotion rate | 0.44 |
| Gate reductie vs trace-only | 0.86 |
| Gate reductie vs trace zonder contradictiecheck | 0.75 |
| Gate precision | 1.00 |
| Gate recall (cases met evidence) | 1.00 |
| Gate F1 | 1.00 |
| Correcte uitkomsten | 1.00 |

Deze laag laat zien dat de Gate discrimineert: hij blokkeert lures en promoot legitieme gaps met evidence. Precision/recall/F1 zijn alleen zinvol als de fixture positieve controles bevat.

## Probe feedback behavioral-laag

| Metric | Waarde |
|---|---:|
| Scenarios | 10 |
| Correcte lifecycle-uitkomsten | 10 |
| Correct-outcome rate | 1.00 |

Deze laag controleert of de probe-feedback lifecycle (reward, penalty, clamping, demotie, status-block) zich gedraagt zoals de 4.6-spec claimt. Het meet mechaniek, niet bruikbaarheid in echte workflows.

## Semantische seed-samenvatting

Aantal promoted seed-vermeldingen in geanalyseerde positieve outputs: **29**.

Let op: dit zijn vermeldingen, geen unieke seeds. Dezelfde seed kan in meerdere suites terugkomen.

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
- Rechtsbevoegdheid bij een geschil tussen een Nederlandse consument en een Amerikaanse webwinkel.
- Afdwingbaarheid van EU-consumentenrecht tegenover een niet-EU retailer.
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

Lees deze analyse in lagen:

1. werkt de basis nog;
2. zie je winst op kleine benchmarks;
3. zie je aanvullende evidencelagen buiten alleen smoke en scenario-suites;
4. blijft de claimgrens expliciet genoeg.

De probe-utility laag is aanvullend bewijs. Een positieve delta betekent hier alleen dat seed-geleide vervolgacties scherper zijn dan brede baselines binnen deze lokale scaffold.
