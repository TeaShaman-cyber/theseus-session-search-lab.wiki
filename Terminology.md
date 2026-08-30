# Terminology

- **Session history** — historical conversation/event material captured from a session source. It is evidence of prior interaction, not semantic memory.
- **Capture adapter** — replaceable component that obtains session material from a source such as a browser exporter, extension, API, or other authoritative source.
- **Transport adapter** — replaceable mechanism moving session artifacts between capture and import, for example Google Drive.
- **Portable session artifact** — capture output satisfying the stable import contract independently of the capture implementation.
- **Raw artifact** — immutable source payload plus integrity/provenance metadata.
- **Normalized corpus** — structured message/event projection derived from raw artifacts.
- **Search projection** — regeneratable index such as SQLite FTS5; never the source authority.
- **Coverage state** — explicit statement about completeness or pagination, such as `PARTIAL_SESSION_SLICE`.
- **Dialogue scope** — visible user/assistant conversational content selected for normal retrieval.
- **Evidence scope** — tool/result material useful for reconstructing operational causality.
- **Trace scope** — optional lower-level execution/tool-call trace excluded from ordinary recall unless explicitly requested.
- **Hidden scope** — system/thought/reasoning-like material excluded from default search projection.

Core epistemic rule:

```text
search miss != event never happened
index hit   != current authority
history     != semantic memory
```
