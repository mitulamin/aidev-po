# Licensing notes

This repo uses three licences, the same split as [ai-sdlc-loop](https://github.com/mitulamin/ai-sdlc-loop). This is not legal advice.

## GPL-3.0 (code)

The text is in [LICENSE](LICENSE). It covers:

- `scripts/`
- `schemas/` (JSON Schema files are treated as code)
- `tests/`, including the fictional fixture products repo under `tests/fixtures/`
- tooling, including workflow files under `.github/workflows/`

Do not replace or edit `LICENSE` without a deliberate decision.

### Vendored from ai-sdlc-loop

`tests/vendor/ai-sdlc-loop/` holds unchanged copies of two files from [ai-sdlc-loop](https://github.com/mitulamin/ai-sdlc-loop), which uses the same licence split: `scripts/register.py` (GPL-3.0) and `data/agent-contract.json` (CC BY-SA 4.0, as ai-sdlc-loop licenses its data files). Its README records the pin.

## CC BY-SA 4.0 (writing)

The text is in [LICENSE-CONTENT](LICENSE-CONTENT). It covers markdown and other writing outside `templates/`:

- `docs/`
- `examples/`
- `README.md`, `AGENTS.md`, `CONTRIBUTING.md`, and this file

Each file is under one licence. `.cursor/` is not in this list: it is generated from `templates/` and is MIT.

## Logo and site assets

The aidev-po logo (the Lens mark in `docs/assets/aidev-po.svg`, its PNG exports and `docs/favicon.ico`) and the rest of the `docs/` site content are CC BY-SA 4.0, copyright Shravi Limited and contributors. Credit them if you reuse the logo or the writing.

## MIT (what is installed into your project)

The text is in [templates/LICENSE](templates/LICENSE), copyright Shravi Limited / Mitul Amin. It covers everything under `templates/`: the agent, skill and command sources (`templates/agents/`, `templates/skills/`, `templates/commands/`), the Cursor rule in `templates/bootstrap/`, and the stage templates. `.cursor/` is generated from those sources and is MIT as well.

Bootstrap copies those texts into a project. The agents, skills, rules and stage templates in that project are MIT. They are not GPL-3.0 and not CC BY-SA 4.0.

Bootstrap also copies the runtime scripts and schemas, which stay GPL-3.0, and two docs plus the worked example, which stay CC BY-SA 4.0, so the agents can run without this checkout. Those copies keep the licence of the files outside `templates/`. The notice written at `.aidev-po/NOTICE.md` says the same thing.

## Your products are yours

Whatever you put in your products repo (outside this checkout) is not part of this repo and is not covered by any licence here. Using aidev-po to produce it does not make it GPL or CC BY-SA. Licence your products repo however you like.

Agent and skill output is only as good as the inputs you gave. Do not paste material into a product you cannot license the way you intend.

## Borrowed material

Content borrowed from other projects keeps its original licence and is credited next to the file that uses it. This repo does not relicense it.
