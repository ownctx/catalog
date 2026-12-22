# ownctx Catalog

Official and community template catalog for [ownctx](https://github.com/ownctx/cli), listed by
`ownctx templates` and interactive `ownctx install`.

## Official templates

Official templates live directly in this repository under `official/` and are cataloged under the `ownctx`
namespace:

| Template | Format | Scope | Source | Description |
| --- | --- | --- | --- | --- |
| [`ownctx/spec-driven`](official/rulesync/spec-driven/) | `rulesync` | `project` | `gh:ownctx/catalog/official/rulesync/spec-driven` | Spec-driven multi-agent workflow with rules, skills, five subagents, and optional modules (`specs`, `decisions`, `hooks`, `ci`, `worktree`). |
| [`ownctx/template-author`](official/rulesync/template-author/) | `rulesync` | `both` | `gh:ownctx/catalog/official/rulesync/template-author` | Skill that extracts an existing repository's agent context into a validated, reusable `ownctx` template. |

Install an official template directly:

```sh
npx ownctx install spec-driven
npx ownctx install template-author
```

## Find and install templates

```sh
npx ownctx templates
npx ownctx templates --category testing
npx ownctx templates --author <namespace> --format claudecode
npx ownctx templates --scope user
```

Each row displays `<namespace>/<id>`, format, scope, catalog, categories, harness fit, and the `install`
command to run:

```sh
npx ownctx install <source>
```

Picking a catalog entry pins its underlying template source directly in `.ownctx/record.json` (or
`.ownctx/record.local.json`), so later commands never depend on the catalog. Non-official templates preview
any scripts, hooks, or tool configs before writing.

## Local and pre-launch testing

All canonical URLs and entry sources in this repository point to `https://github.com/ownctx/catalog`
(`gh:ownctx/catalog`). While testing against a local clone or a temporary remote mirror (such as
`https://github.com/alexandrehaas/ownctx-catalog` prior to moving to the `ownctx` organization), rewrite the
canonical URL with Git's `insteadOf` config without modifying tracked files:

```sh
# Point gh:ownctx/catalog at a local clone
git config --global url."file:///path/to/ownctx-catalog".insteadOf "https://github.com/ownctx/catalog.git"

# Or point at a temporary GitHub remote mirror
git config --global url."https://github.com/alexandrehaas/ownctx-catalog.git".insteadOf "https://github.com/ownctx/catalog.git"
```

Then refresh the catalog cache:

```sh
npx ownctx templates --refresh
```

Remove the rewrite once finished:

```sh
git config --global --unset url."file:///path/to/ownctx-catalog".insteadOf
```

## Repository layout

```text
catalog.json                           # Catalog metadata and closed category list
official/<format>/<id>/                # Official templates hosted directly in this repo
templates/<namespace>/<format>/<id>.json # Catalog entries (ownctx + community)
.github/CODEOWNERS                     # Protects official/, templates/ownctx/, catalog.json, .github/
.github/workflows/entries.yml          # Validates official templates, catalog entries, and PR namespaces
```

## Submit a community template

See [CONTRIBUTING.md](CONTRIBUTING.md) for the submission workflow and template authoring principles.

## License

MIT — see [LICENSE](LICENSE).
