## Checklist

- [ ] Template passes `npx ownctx validate <path-to-template> --strict`
- [ ] Single namespace under `templates/<namespace>/` (no mixed edits to `catalog.json` or `.github/`)
- [ ] `source` is unversioned (`gh:<org>/<repo>[/<path>]`, `@<scope>/<name>`, or `npm:<package>`)
- [ ] `categories` match `catalog.json` and `license` is a valid SPDX expression
- [ ] PR title follows Conventional Commits (e.g. `feat: add alice/api-rules`)
