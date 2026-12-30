# Tests

- `convert/`: fixtures for `convert`, one directory per keyword. Most syntax changes belong here.
- `it-web-try/`: fixtures for `convertString`, i.e. the full page. Any change to `src/html-template.js` changes
  all of these.
- `unit/`: jest tests for the steps that work on `meta` and HTML rather than Markdown.

## Fixtures

Each case is `name.md` + `name.html` (required; the runner crashes without it) + `name.meta.json` (optional;
meta is not checked if absent). Comparison is exact, including whitespace and the key order of the JSON.

The runner (`run-common.js`) takes no arguments; it is controlled by editing constants in the file. Revert them
before committing.

- Run a subset: change `match` to a regex on the fixture path, e.g. `/entity\/erd/`.
- Regenerate expected output: set `replaceOnError = true`. HTML is checked before meta, and only the first
  mismatch per case is rewritten, so run it twice when both changed. Review the result with `git diff`.
- New case: create the `.md` and an empty `.html` (plus an empty `.meta.json` if meta matters), then regenerate.

`ERROR: Duplicate section code…` and `Token with "list_end"/"list_item_end" type was not found.` in the output are
expected. Only the `Tests run:` summary and `Assertion failed` lines matter.

PlantUML URLs in expected HTML are compressed, so a dependency update can change the encoding without changing
the diagram. Decode both before treating it as a regression.
