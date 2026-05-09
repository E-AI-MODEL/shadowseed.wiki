# Retrieval → Model Impact

## Conclusie

**Retrieval + SSOT verhoogt in deze fixture-run de gemeten gap coverage voor alle vectorbackends.**

De beste score is gedeeld door: `memory`, `faiss`, `chroma`.

Deze run gebruikt de fixture-modelbackend. Dat is bewust: zo meet de benchmark eerst het effect van retrieval en SSOT zonder ruis van een echt taalmodel. Een echte SLM-run blijft nodig voor een sterkere claim.

## Vergelijking

| Backend | baseline | retrieval | delta | mean length delta | delta per 100 words |
|---|---:|---:|---:|---:|---:|
| memory | 0.00 | 0.32 | 0.32 | 106.20 | 0.30 |
| faiss | 0.00 | 0.32 | 0.32 | 102.60 | 0.31 |
| chroma | 0.00 | 0.32 | 0.32 | 106.20 | 0.30 |

## Interpretatie

Deze benchmark koppelt retrievalkwaliteit direct aan antwoordkwaliteit. De vraag is niet alleen of de vectorstore de juiste tekst vindt, maar of de opgehaalde SSOT-context leidt tot hogere gap coverage in het antwoord.

De vectorstore blijft een zoeklaag. Hij kent geen gewicht toe en beslist niet over waarheid. De SSOT levert context; de antwoordkwaliteit wordt apart gemeten met coverage ten opzichte van verwachte elementen.

## Grens van de claim

Deze run bewijst geen algemene verbetering van LLMs of SLMs. Hij bewijst dat in deze gecontroleerde fixture-opzet retrieval + SSOT meetbaar kan worden gekoppeld aan outputkwaliteit. Voor een paper-level claim zijn echte SLM-runs, meer scenario’s en blind review nodig.

## Ruwe output

- [Retrieval Model Comparison Raw](Retrieval-Model-Comparison-Raw)

