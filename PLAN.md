# GH600: Infosys News Reader Implementation Plan

## Goal
Build a small, reliable reader that shows the latest publicly available news published by Infosys, using Infosys-owned newsroom sources as the source of truth.

## Scope

### In scope
- Inspect the repository and choose the smallest implementation that fits its existing stack; the current repository is a README-only starting point.
- Identify and use a stable, public Infosys newsroom feed or API if one is officially provided. If not, use the public newsroom listing with conservative requests and parsing; do not rely on undocumented/private endpoints or bypass access controls.
- Fetch and display the 10 newest available items, ordered newest first, with title, publication date when available, and a link to the original Infosys page. Show an excerpt only when the source provides one.
- Support refresh and clear loading, empty, and recoverable error states.
- Keep source retrieval isolated from presentation so source changes can be handled in one place. Add focused tests using saved fixtures or mocked responses; tests must not depend on live Infosys availability.
- Document how to run the reader, its source, and its refresh behavior.

### Out of scope
- News from third-party publishers, social media, or other companies.
- User accounts, personalization, notifications, background polling, persistent article storage, search, sentiment analysis, or AI summaries.
- Any claim that an item is breaking news or editorially verified beyond its publication on an Infosys-owned source.

## Success criteria
1. With a valid mocked source response, the reader renders up to 10 Infosys items and orders dated items from newest to oldest.
2. Each rendered item links to its canonical Infosys article; publication date and excerpt are omitted cleanly when absent.
3. Refresh requests current source data and the UI presents understandable loading, empty, and error states without displaying fabricated or stale-as-current content.
4. Automated tests cover normal parsing/rendering, ordering, missing optional fields, empty results, and source/network failure without requiring a live network.
5. Setup and source details are documented, and no credentials or user data are required.

## Risks and mitigations
| Risk | Mitigation |
| --- | --- |
| Infosys changes or removes its feed/page structure. | Prefer an official feed/API; isolate parsing; validate required fields; surface a recoverable error; cover parsing with fixtures. |
| The upstream site is unavailable, slow, or rate-limits requests. | Use bounded timeouts, fetch only on initial load and explicit refresh, avoid tight polling, and show an actionable error. |
| Browser cross-origin restrictions prevent direct fetching. | Use an appropriate same-origin server-side route if the chosen stack requires it; do not add an unrelated public proxy. |
| Publication dates are missing or inconsistent. | Preserve source order for undated items and avoid inventing dates; test missing-date behavior. |
| Source content contains untrusted markup or unsafe links. | Render text as text, validate article URLs against HTTPS Infosys-owned hosts, and never inject source HTML. |

## Rollback
- Keep the reader and source adapter isolated and avoid database migrations or persistent data formats.
- If the feature fails or the source becomes unusable, revert the implementation PR (or disable/remove the reader route and adapter) and restore the prior landing experience.
- Remove any feature-specific dependency or configuration introduced by the implementation. No credentials or external service state should need rotation or cleanup.

## Delivery sequence
1. Confirm the official source and inspect the repository's existing conventions.
2. Implement the smallest end-to-end reader and source adapter.
3. Add fixture-based tests and user-facing setup/source documentation.
4. Run relevant tests and checks, then open an implementation PR referencing this plan.
