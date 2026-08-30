# Session search contract

Session Search retrieves historical evidence from a normalized corpus.

## Default behavior

Default retrieval should prefer:

```text
dialogue
+
evidence
```

Lower-level trace is opt-in. System/thought/reasoning-like records remain excluded from the ordinary projection.

## Search result semantics

A result should preserve enough provenance to return to the normalized/raw source, such as:

```text
session identity
message/event identity
ordinal/order
author/role
content type
source timestamp where available
source payload page provenance
search scope
```

## Epistemic boundary

```text
search hit  -> historical candidate evidence
search miss -> UNKNOWN unless coverage is known complete
```

Retrieved history must not silently override a current authoritative source.

## Derived projection

SQLite FTS5 is the first verified projection. The index is disposable and regeneratable from supported artifacts; it is never canonical state.
