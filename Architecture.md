# Architecture

The target architecture depends on a stable session-artifact contract, not on a particular browser, extension, cloud drive, or development environment.

```text
replaceable capture adapter
        |
        v
replaceable transport/storage adapter
        |
        v
portable session artifact
        |
        v
import + integrity verification
        |
        v
normalized historical corpus
        |
        v
regeneratable search projection
        |
        v
assistant session_search
```

## Current development path

The first verified development prototype used:

```text
browser
  -> Barn Doctor export
  -> manual Google Drive handoff
  -> development/import work in MarcoPolo
```

These are implementation choices for the current experiment, not runtime requirements.

A public synthetic importer/search test already runs successfully on a GitHub-hosted Ubuntu runner, demonstrating that MarcoPolo is not required by the current runtime mechanism.

## Long-term direction

```text
manual capture + manual handoff
  -> portable standalone runtime
  -> automated handoff/index refresh
  -> direct session integration
  -> browserless authoritative source
```

The capture and transport layers should be independently replaceable without changing search semantics.
