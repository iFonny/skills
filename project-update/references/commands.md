# Commands of an update run

Run each command from the package directory. The report copies these forms into its command blocks.
When the release notes of the run describe a new or better form, use that form and name the one it replaces.

## Inventory

| Command | Usage |
|---|---|
| `pnpm outdated --format json` | List outdated packages and any pnpm-managed runtime or package manager reported by the command. |
| `pnpm audit --json` | List the advisories, with the path of each vulnerable package. |
| `pnpm audit deprecations` | List installed packages marked deprecated by the registry. Available since pnpm 12.24.0. |
| `pnpm audit engines` | List installed packages incompatible with the current Node.js version or platform. Available since pnpm 12.24.0. |
| `pnpm view <pkg> time --json` | Read the publish dates, to apply `minimumReleaseAge`. |
| `pnpm view <pkg> dist-tags --json` | Read the tags, for a prerelease or an `npm:` alias. |
| `pnpm view <pkg>@<version> peerDependencies --json` | Compare the peers of the target with the installed version, for a published package. |

## Updates

| Command | Usage |
|---|---|
| `pnpm update --latest pnpm` | Update a pnpm version managed by the project, when this command applies. |
| `pnpm update --latest <pkgs>` | Update an item. Moves an override since pnpm 12.23.0. |
| `pnpm update --tag <tag> <pkg>` | Take a prerelease target from a dist-tag. Read the version of the tag first: `--tag` can downgrade. |
| `pnpm add [-D] <alias>@npm:<pkg>@<version>` | Update an `npm:` alias, for example `@typescript/native`. |
| `pnpm list <pkg> --depth 0` | Check the installed version after an update. |

## Follow-ups

| Command | Usage |
|---|---|
| `pnpm audit --fix=update --no-add-release-age-exclusions` | Update the vulnerable transitive packages. Only with advisories. |
| `pnpm patch <pkg>@<version>` | Start the redo of a version-bound patch. Finish with `pnpm patch-commit <path>`. |
| `pnpm exec playwright install` | Download the new browsers after a playwright update. |
| `pnpm approve` | Approve what a dependency may do: build scripts, agent skills, permissions. Run it when an install lists packages awaiting approval. |
| `pnpm install` | Only when the project rules ask for it after an update. |

## Checks

Run only the scripts that `package.json` has. Read its `scripts` section, and pick the ones that check the code. Never run a script that writes to the code, for example one that runs `lint:fix` or `format --write`.

| Command | Usage |
|---|---|
| `pnpm <script>` | A check script of the package, under its name in `scripts`: type-check, lint, unused code, and so on. |
| `pnpm <test-script> --run` | Vitest without the watcher. |
| `pnpm <test-script>` | A test runner that does not watch by default. |
