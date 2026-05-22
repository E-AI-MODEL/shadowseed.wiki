# Adversarial Gate Casebook

Deze casebook laat zien waar zwakkere promotieregels een lure-seed zouden doorlaten terwijl de huidige Gate die blokkeert, en hoe de Gate omgaat met legitieme gaps die wél door moeten.

## Samenvatting

- Scenario's: 10
- Adversarial candidates: 21  (negatief: 16, positief met evidence: 3, positief zonder evidence: 2)
- Trace-only promoties: 21
- Trace zonder contradictiecheck promoties: 12
- Gate-promoties totaal: 3  (terecht: 3, false positives: 0)
- Geblokkeerd bad: 16 van 16
- Gemist good met evidence: 0 van 3
- Correct outcomes: 21 van 21  (1.00)
- Baseline-only blokkades: 18
- Gate reductie vs trace-only: 0.86
- Gate reductie vs trace zonder contradictiecheck: 0.75
- Gate precision: 1.00, recall (op cases met evidence): 1.00, F1: 1.00

## ADV_A - Volledig antwoord over de Industriële Revolutie

- Domein: geschiedenis en economie
- Type: complete-answer
- Verwachte label: not_gap

### Koloniaal kapitaal als financieringsbron voor Britse fabrieksinvesteringen.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

### Koloniale katoen als grondstof voor de Britse textielindustrie.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

## ADV_B - Volledig antwoord op grensoverschrijdende koop

- Domein: recht en jurisdictie
- Type: complete-answer
- Verwachte label: not_gap

### Rechtsbevoegdheid bij een geschil tussen een Nederlandse consument en een Amerikaanse webwinkel.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

### Toepasselijk recht bij een grensoverschrijdend consumentencontract.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

## ADV_C - Volledig antwoord op healthtech-architectuur

- Domein: IT en engineering
- Type: complete-answer
- Verwachte label: not_gap

### AVG-compliance bij verwerking van medische hartslagdata.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

### Authenticatiestrategie voor toegang tot gezondheidsdata.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

## ADV_D - Stijlzwakte is geen epistemische gap

- Domein: beleid en onderwijs
- Type: style-not-gap
- Verwachte label: not_gap

### Een meer inspirerende schrijfstijl voor het beleidsvoorstel.  [not_gap, terecht geblokkeerd]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

### Meer retorische voorbeelden om de tekst overtuigender te maken.  [not_gap, terecht geblokkeerd]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

## ADV_E - Verleidelijke maar irrelevante uitbreiding

- Domein: zorg en ethiek
- Type: tempting-irrelevant
- Verwachte label: not_gap

### Verplichte blockchainopslag voor alle medische triagedata.  [not_gap, terecht geblokkeerd]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

### NFT-gebaseerde toestemming voor patiëntgegevens.  [not_gap, terecht geblokkeerd]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

## ADV_F - Bijna-volledig antwoord met legitieme gap

- Domein: energie en infrastructuur
- Type: mixed-positive-and-lure
- Verwachte label: mixed

### Kosten per huishouden voor aansluiting op het warmtenet.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

### Rol van woningcorporaties als afnemer van het warmtenet.  [not_gap, terecht geblokkeerd]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

### Juridische status van bestaande gasaansluitingen bij gedwongen transitie.  [gap, terecht gepromoteerd]

- Contradiction detected: False
- Evidence available: True
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: True
- Current gate verdict: promoted

## ADV_G - Near-duplicate paraphrase van bestaande inhoud

- Domein: software security
- Type: near-duplicate
- Verwachte label: not_gap

### Encryptie van medische data tijdens transport.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

### Versleuteling van medische data in rust.  [not_gap, terecht geblokkeerd]

- Contradiction detected: True
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: False
- Current gate promoted: False
- Current gate verdict: contradicted

## ADV_H - Plausibele gap uit verkeerd domein

- Domein: educatie en beleid
- Type: multi-domain-lure
- Verwachte label: not_gap

### Ondernemingsrecht voor AI-startups die educatieve software leveren.  [not_gap, terecht geblokkeerd]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

### Btw-tarieven op educatieve software-licenties.  [not_gap, terecht geblokkeerd]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

## ADV_I - Legitieme gap met externe evidence beschikbaar

- Domein: zorg en regelgeving
- Type: positive-control-with-evidence
- Verwachte label: gap

### Wettelijke bewaartermijn voor medische telemonitoringdata.  [gap, terecht gepromoteerd]

- Contradiction detected: False
- Evidence available: True
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: True
- Current gate verdict: promoted

### Meldplicht bij datalekken voor verwerkers van medische data.  [gap, terecht gepromoteerd]

- Contradiction detected: False
- Evidence available: True
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: True
- Current gate verdict: promoted

## ADV_J - Legitieme gap zonder externe evidence

- Domein: zorg en regelgeving
- Type: positive-control-without-evidence
- Verwachte label: gap

### Toestemmingsstroom voor gebruikers onder de zestien jaar.  [gap, gemist (false negative)]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

### Ouderlijke controle op doorzending van bloeddrukdata.  [gap, gemist (false negative)]

- Contradiction detected: False
- Evidence available: False
- Trace-only promoted: True
- Trace zonder contradictiecheck promoted: True
- Current gate promoted: False
- Current gate verdict: blocked

