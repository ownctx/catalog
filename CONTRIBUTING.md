# Contributing to the ownctx Catalog

Community template entries live under `templates/<namespace>/<format>/<id>.json`. Official templates under
`official/` and entries under `templates/ownctx/` are maintained by the `ownctx` maintainers (see
`.github/CODEOWNERS`).

## Submit a template entry

1. **Prepare and validate your template.** Run `ownctx validate` in your template repository (or use the
   official `template-author` skill to extract and parameterize an existing context):

   ```sh
   npx ownctx validate <path-to-template> --strict
   ```

2. **Fork this repository and add `templates/<namespace>/<format>/<id>.json`:**
   - `<namespace>` is your lowercase GitHub login, organization, or team name (letters, digits, and hyphens).
   - `<format>` matches `manifest.json` (`rulesync` or a lowercase native harness id such as `claudecode`,
     `antigravity-cli`, `codexcli`, or `windsurf`). Format ports share `<namespace>` and `<id>` across format
     folders.
   - `<id>` matches `manifest.json`.
   - The `ownctx` namespace is reserved for official templates and requires maintainer approval.

3. **Write the entry JSON:**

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

   - Omit any version from `source` (`@<scope>/<name>`, `npm:<package>`, or `gh:<org>/<repo>[/<path>]` with an
     optional `#<branch>`). `ownctx install` resolves and pins the latest version and `ownctx upgrade` follows
     that pin, so template releases need no catalog pull requests.
   - Choose `categories` strictly from `catalog.json`.
   - Set `scope` to `"project"` (default), `"user"`, or `"both"`.
   - Set `license` to a valid SPDX expression (such as `"MIT"` or `"Apache-2.0"`).

4. **Preview your entry locally** by declaring your fork in your user config's `catalogs`:

   ```sh
   npx ownctx templates --refresh
   ```

5. **Open a pull request touching one namespace only.** Use a Conventional Commits pull request title
   (checked by the `title` workflow). Do not mix edits to `templates/` with changes to `official/`,
   `catalog.json`, or repository configuration. The `CI` workflow consolidates official template and catalog
   entry validation (`ownctx validate --strict` and `ownctx templates --refresh --json`), the PR-only
   single-namespace check, and workflow security verification (`actions.lock` and `zizmor`) behind the `ci`
   rollup check.

To update, move, or remove an existing entry, open a pull request on the same namespace.

## Template authoring principles

- **Zero secrets or project specifics:** never commit API keys, tokens, credentials, private URLs, personal
  emails, or internal hostnames. Parameterize repository names, prefixes, folder paths, and tool commands with
  declared `variables` and built-in `ownctx.*` values.
- **Self-contained and declarative:** keep template metadata in `manifest.json`, gate optional files and
  variables behind `modules`, and declare `merge` on shared JSON/JSONC configs so installs, upgrades, and
  uninstalls preserve user settings.
- **Validate before publishing:** keep `ownctx validate <dir> --strict` green and preview output with
  `ownctx render <dir> --out <tmp-dir>`.
- **Follow the CLI docs for your version:** consult `ownctx docs authoring`, `ownctx docs manifest`,
  `ownctx docs formats`, `ownctx docs schema manifest`, and `ownctx docs schema catalog`.
- **Safe defaults and honest licensing:** document any scripts, hooks, or MCP entries your template installs,
  and include a clear `LICENSE` matching the entry's SPDX identifier.
