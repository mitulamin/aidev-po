# Changelog

All notable changes to this repo.

## Unreleased

### Added

- Target-repo rule. Before writing a spec or any other deliverable for new work, `po` settles which repo it goes in. If the request does not name one, it asks and waits. Options, recommendation first: a new private repo bootstrapped with aidev-po's bootstrap script, with the spec as its first PR; an existing repo the requester names; the products repo, as a product folder. The choice is recorded as a decision and restated in the PR or reply that delivers the spec. A new project's spec may be committed into that bootstrapped project. `products-dir.py` still refuses the aidev-po tool checkout; from a bootstrapped project it may record that project when that is the chosen home. The handoff skill writes the gate bundle to the chosen repo.

- Additive `AGENTS.md` bootstrap. Each tool owns sections wrapped in `<!-- <tool-id>:begin <section-id> -->` ... `<!-- <tool-id>:end <section-id> -->`. Tool ids are `aidev-discovery`, `aidev-po` and `ai-sdlc-loop`. Missing file: create it with this tool's sections. Existing file: append only missing aidev-po sections. Never edit, reorder or remove text outside those markers, and never duplicate a section. Re-running is a no-op. One section states the routing: aidev-discovery leads discovery; aidev-po (agent `po`) leads product definition and specs; ai-sdlc-loop (agent `SDLC`) leads plan, build, test and ship. The always-on Cursor rule defers to that routing.

### Changed

- References to ai-sdlc-loop's coordinator now say `SDLC`.
