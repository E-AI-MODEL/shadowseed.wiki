# SSOT Falsification Run

## Conclusie

**De falsification-tests zijn geslaagd.**

Deze run test of de SSOT-laag niet naïef elke bron als bewijs accepteert.

## Wat wordt getest

- Een irrelevant of fout document mag geen seed promoten.
- LLM-output met `llm_proposed` mag geen seed valideren.
- Pas na menselijke verificatie via `verify_chunk()` mag een chunk als evidence tellen.
- Rejected chunks mogen nooit seeds valideren.

## Waarom dit belangrijk is

Dit bewaakt het verschil tussen gewone retrieval en SSL met gecontroleerde validatie. Een document of modelantwoord is niet automatisch waarheid. De Validation Gate blijft leidend.

## Testoutput

```text
...                                                                      [100%]
3 passed in 0.18s
```

## Grens van de claim

Deze run gebruikt kleine unit/integratietests. Hij bewijst dat de veiligheidsregels in de huidige implementatie werken, niet dat alle mogelijke slechte documenten of bronconflicten al zijn afgedekt.

## Commit

`512dd703211708a44ad133ea916733421fede456`
