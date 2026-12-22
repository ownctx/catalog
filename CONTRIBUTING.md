# Contributing to the ownctx Catalog

Community template entries live under `templates/<namespace>/<format>/<id>.json`. Official template source files live
in [`ownctx/templates`](https://github.com/ownctx/templates), and entries under `templates/ownctx/` are maintained by
`@ownctx/maintainers` (see `.github/CODEOWNERS`).

For the full catalog specification and JSON Schema, run the built-in CLI docs:

```sh
npx ownctx docs catalog
npx ownctx docs schema catalog-entry
```

## Submit a template entry

1. **Validate your template strictly** in your template repository (or extract one with `template-author`):

   ```sh
   npx ownctx validate <path-to-template> --strict
   ```

2. **Fork this repository and add `templates/<namespace>/<format>/<id>.json`**:
   - `<namespace>` is your lowercase GitHub login, organization, or team name (`ownctx` is reserved for official
     templates).
   - `<format>` and `<id>` match your template's `manifest.json` (`rulesync` or a lowercase native agent ID such as
     `claudecode`, `antigravity-cli`, `codexcli`, or `windsurf`). Format ports share `<namespace>` and `<id>` across
     format folders.

3. **Write the entry JSON** (validated against `ownctx docs schema catalog-entry`):

   ```json
   {
     "$schema": "https://raw.githubusercontent.com/ownctx/cli/main/schemas/catalog-entry.json",
     "source": "gh:<org>/<repo>[/<path>]",
     "description": "Concise single-line summary of what the template provides.",
     "scope": "project",
     "categories": ["testing"],
     "tags": ["node", "vitest"],
     "license": "MIT"
   }
   ```

   - Omit versions from `source` (`ownctx install` pins the latest version and `ownctx upgrade` follows that pin, so
     new template releases need no catalog pull requests).
   - Pick `categories` from `catalog.json`, set `scope` to `"project"`, `"user"`, or `"both"`, and use a valid SPDX
     `license`.

4. **Preview your entry locally** by adding your fork to `catalogs` in your user `config.json` (or via
   `OWNCTX_CATALOGS`):

   ```sh
   npx ownctx templates --refresh
   ```

5. **Open a pull request touching one namespace only** with a Conventional Commits pull request title (enforced by the
   `title` workflow). Do not mix edits to `templates/` with changes to `catalog.json` or `.github/`. CI runs
   `ownctx templates --refresh --json`, the single-namespace check, and workflow hardening (`zizmor` + `actions.lock`)
   behind the `ci` rollup check.

To update, move, or remove an existing entry, open a pull request on the same namespace.

## Template authoring guidelines

- Keep secrets, tokens, private URLs, and hardcoded project paths out of template files; parameterize with Liquid
  `variables` and built-in `ownctx.*` values.
- Follow the authoring and publishing guides via `ownctx docs authoring` or
  [Templates and authoring](https://github.com/ownctx/cli/blob/main/docs/templates/README.md).
- Report security issues privately via the
  [Security policy](https://github.com/ownctx/.github/blob/main/SECURITY.md).

## Local testing with Git `insteadOf`

For maintainers and contributors testing local clones or staging forks against canonical `gh:ownctx/catalog` and
`gh:ownctx/templates` URLs without editing tracked files:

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
