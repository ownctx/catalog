# ownctx Catalog

Official and community template index for [`ownctx`](https://github.com/ownctx/cli), used by `ownctx templates` and
interactive `ownctx install`.

## How the index works

`templates/` is a pure JSON metadata index: each `templates/<namespace>/<format>/<id>.json` file is a small pointer
describing a template and its source. Official template source files live in
[`ownctx/templates`](https://github.com/ownctx/templates) rather than inside this repository, and picking a catalog
entry during `ownctx install` pins the template's real source directly in `.ownctx/record.json` (or
`.ownctx/record.local.json`). After install, `upgrade`, `module`, and `reconfigure` have zero dependency on this
catalog.

Private company catalogs use this exact same layout — see
[Teams and organizations](https://github.com/ownctx/cli/blob/main/docs/teams.md#declare-organization-catalogs).

## Official templates

| Template | Format | Scope | What it gives you |
| --- | --- | --- | --- |
| [`ownctx/spec-driven`](https://github.com/ownctx/templates/blob/main/rulesync/spec-driven/README.md) | `rulesync` | `project` | Structured `/plan` → `/build` → `/ship` workflow scaled to task size, wired into your repository's own lint and test commands, with fresh diff review and five opt-in modules. |
| [`ownctx/template-author`](https://github.com/ownctx/templates/blob/main/rulesync/template-author/README.md) | `rulesync` | `both` | Temporary helper skill installed with `--gitignored` to extract, scrub, and validate your repository's existing agent context into a reusable template. |

Install an official template directly:

```sh
npx ownctx install spec-driven
npx ownctx install template-author --gitignored --yes
```

## Discover and install templates

```sh
npx ownctx templates
npx ownctx templates --category testing
npx ownctx templates --author <namespace> --format claudecode
npx ownctx templates --scope user
```

Each row prints `<namespace>/<id>`, format, scope, categories, agent fit, and the exact `install` command:

```sh
npx ownctx install <source>
```

Non-official templates preview any scripts, hooks, or tool configs before writing (and require `--trust` alongside
`--yes`). See the [Command guide](https://github.com/ownctx/cli/blob/main/docs/commands.md#templates) for filtering
options.

## Repository layout

```text
catalog.json                             # Catalog metadata and category list
templates/<namespace>/<format>/<id>.json # Pure JSON metadata pointers (no template source files)
.github/CODEOWNERS                       # Protects templates/ownctx/, catalog.json, .github/
.github/dependabot.yml                   # Weekly grouped GitHub Actions updates
.github/workflows/ci.yml                 # Validates catalog entries, PR namespaces, and workflows
.github/workflows/title.yml              # Enforces Conventional Commits pull request titles
.github/workflows/actions.lock           # Locks direct and transitive workflow action commits
```

## Submit a community template

See [CONTRIBUTING.md](CONTRIBUTING.md) for the submission steps and local testing instructions.

## License

MIT — see [LICENSE](LICENSE).
