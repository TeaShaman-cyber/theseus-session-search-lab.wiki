# Session artifact contract

The portable session artifact is the stable seam between capture and Session Search.

## Required semantics

A supported artifact/import adapter must provide or derive:

```text
artifact format/version
integrity/provenance
session identity
ordered message/event records
role/content type
coverage/pagination state
timestamps when available
```

## Integrity

Where a manifest supplies byte counts or SHA-256 hashes, import must verify them before treating payload members as observed source material.

A failed integrity check is a failed import, not a warning.

## Coverage

Completeness must be explicit. A capture with an earlier page is classified as partial, for example:

```text
PARTIAL_SESSION_SLICE
```

Search miss over incomplete coverage remains `UNKNOWN`.

## Privacy

Portable support code and synthetic fixtures may be public. Real raw session artifacts, conversation text, private source identifiers, credentials, and account-specific metadata are not public research fixtures by default.
