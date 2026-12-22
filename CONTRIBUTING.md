# Contributing to the ownctx Catalog

Community entries live under `templates/<namespace>/<format>/<id>.json`. Official entries under `templates/ownctx/` are
maintained by `@ownctx/maintainers` (see `.github/CODEOWNERS`), with source files in
[`ownctx/templates`](https://github.com/ownctx/templates).

For the full specification and JSON Schema: `npx ownctx docs catalog` and `npx ownctx docs schema catalog-entry`.

## Submit a template entry

1. **Validate your template strictly** in its own repository:

   ```sh
   npx ownctx validate <path-to-template> --strict
   ```

2. **Add `templates/<namespace>/<format>/<id>.json`** on a branch in your fork:
   - `<namespace>`: your lowercase GitHub login, org, or team (`ownctx` is reserved).
   - `<format>` and `<id>`: match your template's `manifest.json` (`rulesync` or a lowercase native agent ID like
     `claudecode`, `antigravity-cli`, `codexcli`, or `windsurf`). Format ports share `<namespace>` and `<id>`.

   Example — `templates/alice/claudecode/api-rules.json` (see live entry
   [`templates/ownctx/rulesync/spec-driven.json`](templates/ownctx/rulesync/spec-driven.json)):

   ```json
   {
     "$schema": "https://raw.githubusercontent.com/ownctx/cli/main/schemas/catalog-entry.json",
     "source": "gh:alice/api-rules",
     "description": "API design, error-handling, and REST validation rules for Node.js services.",
     "scope": "project",
     "categories": ["backend", "rules"],
     "tags": ["api", "node", "rest"],
     "license": "MIT"
   }
   ```

   - `source`: unversioned `gh:<org>/<repo>[/<path>]` or npm (`@<scope>/<name>` / `npm:<package>`). Omit versions —
     `ownctx install` pins the latest and `ownctx upgrade` follows it.
   - `categories`: pick from `catalog.json` (`workflow`, `authoring`, `rules`, `skills`, `testing`, `frontend`,
     `backend`, `devops`, `security`).
   - `scope`: `"project"`, `"user"`, or `"both"`. `license`: valid SPDX expression.

   > **Web UI shortcut:** For a single entry, you can skip cloning — click **Add file → Create new file**, type
   > `templates/<namespace>/<format>/<id>.json`, commit to a new branch, and edit the default PR title to a
   > Conventional Commits title (see step 4).

3. **Preview locally** — commit your new entry on the branch first, then run:

   ```sh
   OWNCTX_CATALOGS="file://$PWD#$(git branch --show-current)" npx ownctx templates --refresh
   ```

   Or preview a pushed fork branch with `OWNCTX_CATALOGS="gh:<you>/catalog#<branch>" npx ownctx templates --refresh`.

4. **Open a pull request** touching **one namespace only** (do not mix `templates/` edits with `catalog.json` or
   `.github/`) with a Conventional Commits title, e.g. `feat: add alice/api-rules`.

To update, move, or remove an entry, open a pull request on the same namespace.

## Guidelines

- Keep secrets, tokens, private URLs, and hardcoded paths out of templates; see `ownctx docs authoring` or
  [Templates and authoring](https://github.com/ownctx/cli/blob/main/docs/templates/README.md).
- Report security issues privately via the
  [Security policy](https://github.com/ownctx/.github/blob/main/SECURITY.md).

## Local testing with Git `insteadOf`

For maintainers and contributors testing local clones against canonical `gh:ownctx/catalog` and `gh:ownctx/templates`
URLs without editing tracked files:

```sh
# Point gh:ownctx/catalog (and optionally gh:ownctx/templates) at local clones
git config --global url."file:///path/to/catalog".insteadOf "https://github.com/ownctx/catalog.git"
git config --global url."file:///path/to/templates".insteadOf "https://github.com/ownctx/templates.git"

# Refresh the catalog cache
npx ownctx templates --refresh

# Remove the rewrites once finished
git config --global --unset url."file:///path/to/catalog".insteadOf
git config --global --unset url."file:///path/to/templates".insteadOf
```
