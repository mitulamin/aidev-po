<!-- aidev-po:begin role -->
## aidev-po

aidev-po (agent `po`) leads product definition and specs.

Route the request using the marked sections in this file:

- aidev-discovery leads discovery.
- aidev-po (agent `po`) leads product definition and specs.
- ai-sdlc-loop (agent `SDLC`) leads plan, build, test and ship.

If this request belongs to another of those tools, follow that tool's sections.
<!-- aidev-po:end role -->

<!-- aidev-po:begin install -->
## aidev-po install

This project has aidev-po installed (see `.aidev-po/install.json`). `po` takes a product idea through discovery stages to a design specification, with `/po-start` or by acting as `po` as `.cursor/agents/po.md` describes.

Before writing a spec or any other deliverable for new work, settle which repo it goes in. If the request does not name one, ask the requester and wait. Offer, with the recommendation first: (1) a new repo for this work (suggest a name; private by default), bootstrapped with aidev-po's bootstrap script, with the spec as its first PR; (2) an existing repo the requester names; (3) the products repo, as a product folder. Do not pick a repo because it is the subject of the work, the one the environment lists, or the one used last. Record the chosen repo as a decision and restate it in the PR or reply that delivers the spec. A new project's spec may be committed into that bootstrapped project repo as its first PR when the requester chooses that.

The products repo, when used, is a separate git repo found with `python3 .aidev-po/scripts/products-dir.py --json`. Other tools keep their own files. Do not edit or reorder text outside aidev-po's markers in this file.
<!-- aidev-po:end install -->
