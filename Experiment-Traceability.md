# Experiment traceability

Every research change should have a visible reason and evidence chain:

```text
Issue / research question
        |
        v
bounded commit(s)
        |
        v
workflow / execution
        |
        v
artifact + receipt
        |
        v
verification / disposition
```

## Commit rule

While an experiment is open, commits reference its governing Issue, for example:

```text
feat: add portable importer (refs #1)
test: define artifact conformance cases (refs #2)
```

Use `closes #N` / `fixes #N` only for intentional final disposition.

A green workflow proves only its declared postcondition. It does not prove source completeness, retrieval quality, or architectural acceptance.

GitHub Project is a coordination view. Repository history, exact workflow runs, receipts, and verified Issue evidence remain authoritative for their respective claims.
