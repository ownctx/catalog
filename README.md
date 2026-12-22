# ownctx Catalog

Official and community template catalog for [ownctx](https://github.com/ownctx/cli), listed by
`ownctx templates` and interactive `ownctx install`.

## Official templates

`templates/` is a pure JSON metadata index: every `templates/<namespace>/<format>/<id>.json` file is a
small (~9-line) pointer describing a template and its source, matching the exact same index layout used by
community and enterprise catalogs. Official template source files (`manifest.json`, `files/`, etc.) live
separately under `official/<format>/<id>/` rather than inside `templates/`, so nothing is duplicated:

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
(`gh:ownctx/catalog`). While testing against a local clone or a temporary remote mirror (such as a fork
or staging repository), rewrite the canonical URL with Git's `insteadOf` config without modifying
tracked files:

```sh
# Point gh:ownctx/catalog at a local clone
git config --global url."file:///path/to/catalog".insteadOf "https://github.com/ownctx/catalog.git"

# Or point at a temporary GitHub remote mirror
git config --global url."https://github.com/<owner>/catalog.git".insteadOf "https://github.com/ownctx/catalog.git"
```

Then refresh the catalog cache:

```sh
npx ownctx templates --refresh
```

Remove the rewrite once finished:

```sh
git config --global --unset url."file:///path/to/catalog".insteadOf
```

## Repository layout

```text
catalog.json                           # Catalog metadata and closed category list
official/<format>/<id>/                # Official template source files (manifest.json, files/, etc.)
templates/<namespace>/<format>/<id>.json # Pure JSON metadata index (~9-line source pointers; no template files)
.github/CODEOWNERS                     # Protects official/, templates/ownctx/, catalog.json, .github/
.github/dependabot.yml                 # Weekly grouped GitHub Actions updates with a 7-day cooldown
.github/workflows/ci.yml               # Validates official templates, catalog entries, PR namespaces, and workflows
.github/workflows/title.yml            # Enforces Conventional Commits pull request titles
.github/workflows/actions.lock         # Locks direct and transitive workflow action commits
MAINTAINERS.md                         # Project maintainers and contact details
```

## Submit a community template

See [CONTRIBUTING.md](CONTRIBUTING.md) for the submission workflow and template authoring principles.
Active maintainers are listed in [MAINTAINERS.md](MAINTAINERS.md).

## License

MIT — see [LICENSE](LICENSE).
