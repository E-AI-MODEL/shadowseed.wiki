# SSOT Falsification Run

## Conclusie

**De falsification-tests zijn niet geslaagd.**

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
.F.                                                                      [100%]
=================================== FAILURES ===================================
___________ test_llm_proposed_chunks_do_not_validate_until_verified ____________

    def test_llm_proposed_chunks_do_not_validate_until_verified():
        manager, ssot = make_manager_and_ssot()
        seed_id = prepare_open_seed(
            manager,
            "Toepasselijk recht bij een grensoverschrijdend consumentencontract.",
        )
    
        chunk_ids = ssot.ingest_from_llm_output(
            "Bij een grensoverschrijdend consumentencontract moet het toepasselijk recht worden vastgesteld. "
            "Het toepasselijk recht bepaalt welke consumentenregels gelden.",
            doc_id="llm_proposal_001",
            chunk_words=8,
        )
    
        validations_before_verification = ssot.validate_open_seeds_against_ssot(
            threshold=0.0,
            top_k=5,
            max_evidence_per_seed=4,
        )
        seed_before = manager.get_seed(seed_id)
    
        assert chunk_ids
        assert validations_before_verification == []
        assert seed_before.status != SeedStatus.PROMOTED
        assert seed_before.weight == 0.0
        assert seed_before.evidence_count == 0
    
        for chunk_id in chunk_ids:
            ssot.verify_chunk(chunk_id, verifier="test_human")
    
        validations_any = []
        for _ in range(4):
            vals = ssot.validate_open_seeds_against_ssot(
                threshold=0.0,
                top_k=5,
                max_evidence_per_seed=4,
            )
            if vals:
                validations_any = vals
    
        seed_after = manager.get_seed(seed_id)
    
        assert validations_any
        assert seed_after.evidence_count >= 2
>       assert seed_after.status == SeedStatus.PROMOTED
E       AssertionError: assert <SeedStatus.ACTIVE: 'ACTIVE'> == <SeedStatus.P...D: 'PROMOTED'>
E         
E         - PROMOTED
E         + ACTIVE

tests/test_ssot_falsification.py:101: AssertionError
=========================== short test summary info ============================
FAILED tests/test_ssot_falsification.py::test_llm_proposed_chunks_do_not_validate_until_verified - AssertionError: assert <SeedStatus.ACTIVE: 'ACTIVE'> == <SeedStatus.P...D: 'PROMOTED'>
  
  - PROMOTED
  + ACTIVE
1 failed, 2 passed in 0.14s
```

## Grens van de claim

Deze run gebruikt kleine unit/integratietests. Hij bewijst dat de veiligheidsregels in de huidige implementatie werken, niet dat alle mogelijke slechte documenten of bronconflicten al zijn afgedekt.

## Commit

`8ece0be4d9d0c36dc3d89691779f272e25496002`
