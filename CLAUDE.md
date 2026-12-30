# casefu-converter

Converts Markdown with CaseFu keywords (`Screen:`, `Entity:`, `Actor:`, `UC:`, `Form:`, `Attributes:`…)
into an HTML functional specification.

## Commands

- `npm test` **exits 0 even when fixture tests fail**. Only the jest suite sets the exit code. Read the
  `Tests run: N, errors: M` lines printed by `test:template` and `test:it`.
- Single jest test: `npx jest test/unit/merge-meta.test.js`. For fixtures, see `test/CLAUDE.md`.
- `npm run standard` rewrites files (`--fix`). To check only: `npx standard`.
- `npm run build` also copies the bundle outside this repo, to `../casefu-web/src/assets/js/casefu.js`.
  casefu-web has since moved to Vite and keeps that file in `public/assets/js/`, so the copy lands in the
  wrong place. Don't run the build just to verify a change.

## Two consumers, two entry points

`src/index.js` exports are a public API:

- **casefu-web** (browser) uses `convertString`, exposed as `window.CaseFuConverter`. It handles one document.
- **casefu-cli** (`../casefu-cli/src/lib/build.js`) runs the individual steps itself over many files:
  `convert` each file, `mergeMeta` across all, then `expandComputed` and `transformInnerLinks` per file, then
  the search and overview sections and `htmlTemplate`.

A new pipeline step added only to `convertString` never reaches the CLI. `src/` must also stay
browser-compatible (no `fs` etc.).

## How conversion works

`convert` lexes with marked, rewrites the token stream, then hands it to marked's parser:

- `src/common.js` holds one module-global context (cursor `i`, output `work`, `in*` flags, `meta`), reset on
  every `convert`. Everything reads it implicitly, so conversion must stay synchronous.
- Every handler must advance the cursor (`next()`, or `keep()` to also emit the token), or `process` loops
  forever.
- The `else if` order in `processTopLevelToken` is significant: it dispatches on token type plus the `in*` flags.
- A new block type needs its end handled twice in `src/index.js`: when the next heading arrives, and at end of
  input in `process`.

References can point to sections in other files, so they resolve in a second phase, after `mergeMeta`:

- `convert` leaves a `<div id="section-computed-CODE"/>` placeholder, which `expandComputed` replaces by exact
  string match with "Refers to", "Referred from" and the ERD.
- `backReferences` is only filled in by `mergeMeta`; it is always empty in `convert` output.
- Attributes are referenced as `EntityCode.attributeCode`. `meta.attributeToEntity` maps these to the entity,
  and links to them are rewritten to the entity's section.

Section codes come from backticks in the heading, otherwise they are derived from the name, differently per type:
screens `/lower/case`, entities and actors `PascalCase`, use cases `Dash-separated`. Specs link to these codes,
so changing a derivation breaks users' documents.

## Dependencies

- `marked` is pinned to 0.7.0. The code relies on its flat token stream (`list_item_start`/`list_item_end`…),
  on `work.links`, and on patching `Renderer.prototype.link` (`src/marked-link.js`), so upgrading is a rewrite.
- Generated HTML targets Bootstrap 4 and Font Awesome 5 class names, loaded from CDNs in `src/html-template.js`.
- Diagrams are image URLs with the PlantUML source encoded in them, served by `img.plantuml.biz`.

## Conventions

- Commit messages: `feat:`, `fix:`, `test:`, `chore:`, `docs:` plus a capitalised summary.
