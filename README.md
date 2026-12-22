# ownctx Catalog

Official and community template catalog for [ownctx](https://github.com/ownctx/cli), listed by
`ownctx templates` and interactive `ownctx install`.

## Official templates

`templates/` is a pure JSON metadata index: every `templates/<namespace>/<format>/<id>.json` file is a
small (~9-line) pointer describing a template and its source, matching the exact same index layout used by
community and enterprise catalogs. Official template source files (`manifest.json`, `files/`, etc.) live in
[ownctx/templates](https://github.com/ownctx/templates) under `<format>/<id>/` rather than inside this
catalog repository, so nothing is duplicated:

| Template | Format | Scope | Source | Description |
| --- | --- | --- | --- | --- |
| [`ownctx/spec-driven`](https://github.com/ownctx/templates/tree/main/rulesync/spec-driven) | `rulesync` | `project` | `gh:ownctx/templates/rulesync/spec-driven` | Spec-driven multi-agent workflow with rules, skills, five subagents, and optional modules (`specs`, `decisions`, `hooks`, `ci`, `worktree`). |
| [`ownctx/template-author`](https://github.com/ownctx/templates/tree/main/rulesync/template-author) | `rulesync` | `both` | `gh:ownctx/templates/rulesync/template-author` | Skill that extracts an existing repository's agent context into a validated, reusable `ownctx` template. |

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

All canonical catalog URLs point to `https://github.com/ownctx/catalog` (`gh:ownctx/catalog`), and official
entries point to `https://github.com/ownctx/templates` (`gh:ownctx/templates`). While testing against local
clones or temporary remote mirrors (such as forks or staging repositories), rewrite the canonical URLs with
Git's `insteadOf` config without modifying tracked files:

```sh
# Point gh:ownctx/catalog (and optionally gh:ownctx/templates) at local clones
git config --global url."file:///path/to/catalog".insteadOf "https://github.com/ownctx/catalog.git"
git config --global url."file:///path/to/templates".insteadOf "https://github.com/ownctx/templates.git"

# Or point at temporary GitHub remote mirrors
git config --global url."https://github.com/<owner>/catalog.git".insteadOf "https://github.com/ownctx/catalog.git"
git config --global url."https://github.com/<owner>/templates.git".insteadOf "https://github.com/ownctx/templates.git"
```

Then refresh the catalog cache:

```sh
npx ownctx templates --refresh
```

Remove the rewrites once finished:

```sh
git config --global --unset url."file:///path/to/catalog".insteadOf
git config --global --unset url."file:///path/to/templates".insteadOf
```

## Repository layout

```text
catalog.json                           # Catalog metadata and closed category list
templates/<namespace>/<format>/<id>.json # Pure JSON metadata index (~9-line source pointers; no template files)
.github/CODEOWNERS                     # Protects templates/ownctx/, catalog.json, .github/
.github/dependabot.yml                 # Weekly grouped GitHub Actions updates with a 7-day cooldown
.github/workflows/ci.yml               # Validates catalog entries, PR namespaces, and workflows
.github/workflows/title.yml            # Enforces Conventional Commits pull request titles
.github/workflows/actions.lock         # Locks direct and transitive workflow action commits
```

## Submit a community template

See [CONTRIBUTING.md](CONTRIBUTING.md) for the submission workflow and template authoring principles.

## License

MIT — see [LICENSE](LICENSE).
