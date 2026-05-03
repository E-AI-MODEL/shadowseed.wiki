# Full Validation Sweep

## Conclusie

| Onderdeel | Status |
|---|---|
| Core tests and SSL suites | failure |
| Vector and SSOT backends | success |

## Wat deze sweep draait

- volledige pytest-suite
- Gap-Test Suite
- False-positive Suite
- Benefit Suite
- Model Benefit fixture
- analyse-output
- vectorstore smoke voor memory, FAISS en Chroma
- SSOT smoke voor memory, FAISS en Chroma
- retrieval benchmark voor memory, FAISS en Chroma
- retrieval → model fixture benchmark voor memory, FAISS en Chroma

## Niet inbegrepen

Echte HF/SLM-runs worden bewust niet automatisch meegedraaid. Die blijven handmatig via , omdat modeldownloads traag en geheugenintensief kunnen zijn.

## Commit


