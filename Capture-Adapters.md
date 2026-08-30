# Capture adapters

A capture adapter converts a session source into a portable session artifact.

## Adapter boundary

An adapter should expose enough information for downstream import to determine:

- payload identity and format version;
- integrity hashes/byte counts where available;
- session/conversation identity inside the artifact format;
- message/event ordering information;
- pagination or coverage state;
- source timestamps/provenance;
- content classes needed for safe default indexing.

The adapter must not require the search layer to understand capture-specific UI behavior.

## Current adapter

The first development prototype observed `barn-doctor-export:v1` from Barn Doctor 0.2.3. It is one adapter, not the Session Search architecture.

## Transport is separate

Google Drive is currently a convenient transport/storage adapter. It is not compiled into the core importer/search contract.

Future adapters may use another file store, direct local handoff, browser integration, or a browserless authoritative source.
