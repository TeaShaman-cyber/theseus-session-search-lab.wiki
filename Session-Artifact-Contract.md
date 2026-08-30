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

Completeness must be explicit. The current importer distinguishes:

```text
PARTIAL_SESSION_SLICE
  oldest observed page still has_previous_page=true

COMPLETE_EXPOSED_CONVERSATION
  oldest observed page has_previous_page=false
```

`COMPLETE_EXPOSED_CONVERSATION` is scoped to the conversation history exposed by the captured source. It does not imply completeness across other chats, deleted history, inaccessible branches, or provider state that was never exposed.

Search miss over incomplete coverage remains `UNKNOWN`.

## Multi-page provenance

For paginated artifacts, import preserves each captured payload page with:

```text
capture sequence
member name
start/end cursor
has_previous_page / has_next_page
message count
time bounds when available
```

Messages retain links back to their source payload page(s). Identical repeated `message_id` objects may be deduplicated; conflicting duplicates are a hard import failure.

## Privacy

Portable support code and synthetic fixtures may be public. Real raw session artifacts, conversation text, private source identifiers, credentials, and account-specific metadata are not public research fixtures by default.
