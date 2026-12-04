# Development

This repository combines each supported upstream skill collection into one Agent Skills package. The generated `SKILL.md` is a small router. The original workflow instructions live under `references/` and load only when the task needs them.

Do not edit generated files under `skills/` by hand. Change `scripts/sync-upstreams.ts`, then regenerate them.

## Requirements

- Git
- [Bun](https://bun.sh/)
- Node.js 26.14.0 for bundled Node scripts, pinned in `mise.toml`
- [uv](https://docs.astral.sh/uv/) with Python 3.11 or later
- `actionlint` for GitHub Actions checks

## Add an upstream source

### 1. Check the source

Confirm these points before code changes:

- The repository publishes skill folders or plain Markdown skill sources that the adapter can read.
- Each `SKILL.md` has YAML frontmatter with string `name` and `description` fields.
- The source license permits redistribution and modification.
- One upstream skill can act as the combined router, or you can write a small router in the adapter.
- References and scripts can remain inside one Agent Skills package.

The current generator accepts Apache License 2.0 sources and explicitly handles MIT for Expo, including its bundled copyright notices. If a source uses another license, add explicit license handling before you import it. Update the generated frontmatter and `NOTICE.md` text for that license.

### 2. Register the source

Add an entry to `upstreams.json`:

```json
"example": {
  "repository": "https://github.com/example/skills.git",
  "revision": "",
  "workflows": []
}
```

`revision` is a real pin. `bun run sync` fetches that commit and regenerates the skills from it, so the output is the same on every machine. CI runs a pinned sync and fails when `skills/` differs, which catches hand edits under `skills/`. Only `bun run sync -- --update` fetches the latest upstream commit and writes its SHA to `revision`. The sync also replaces `workflows` with the generated workflow list. Do not maintain those two values by hand after the first sync. A new source with an empty `revision` starts from the latest commit.

Add the new key to the `Manifest` type in `scripts/sync-upstreams.ts`:

```ts
type Manifest = Record<"ax" | "cloudflare" | "convex" | "expo" | "software-mansion" | "callstack" | "clerk" | "emil-kowalski" | "jakub-krehel" | "example", SourceConfig>;
```

### 3. Add a source adapter

Add `syncExample(checkout: Checkout)` beside the existing `syncConvex` and `syncCloudflare` functions. The adapter must produce this layout:

```text
skills/example/
|-- SKILL.md
|-- references/
|   |-- workflow-a.md
|   `-- workflow-a/
|       `-- detail.md
`-- scripts/
    `-- workflow-a/
        `-- helper.sh
```

The package must contain only one file named `SKILL.md`. Convert each upstream sub-skill body into `references/<skill-name>.md`. Put that sub-skill's supporting files under `references/<skill-name>/`. Put its scripts under `scripts/<skill-name>/`.

Use the shared helpers where they fit:

- `sourceSkills` reads and sorts upstream skills.
- `sourceMarkdownSkills` reads and sorts a directory of Markdown skill sources.
- `resetDirectory` removes the previous generated package with a path guard.
- `writeMarkdown` adds the source revision notice and normalizes Markdown.
- `copyTree` copies nested references or scripts.
- `frontmatter` writes metadata for the combined skill.
- `workflowList` builds router links from upstream names and descriptions.

Rewrite relative links after files move. A link that was relative to a sub-skill directory will usually need the sub-skill name as a prefix. Add a guard for any source-specific rewrite that depends on exact upstream text. The guard must stop the sync when that text changes.

Keep the combined router short. It must tell the agent when to load each workflow reference. Shared rules can stay in the router. Detailed workflow instructions belong in references. Do not write a section about sources, attribution, or licenses into the router. `frontmatter` records the upstream repository and revision, and the adapter's return value becomes the `NOTICE.md` section. `bun run check` rejects such a heading in `SKILL.md`.

### 4. Connect the adapter

In `syncBundle` and the bundle registry:

1. Add the bundle to `bundleNames`, then clone its registered source with `clone("example")`.
2. Check its license.
3. Run `syncExample`.
4. Store its revision and workflow list in `manifest.example`.
5. Return its attribution and modification section for `NOTICE.md`. The main loop replaces only the selected bundle’s notice.

The general checker reads every entry in `upstreams.json`. It will then check that each recorded workflow has a reference and a router link. Add a source-specific check to `scripts/check.ts` when the source has required scripts, fixed files, or another rule that the general checks cannot prove.

### 5. Document the skill

Add the combined skill to the list in `README.md`. State what it covers and why one router replaces the upstream skill set.

The GitHub workflow already stages `NOTICE.md`, `upstreams.json`, and the full `skills/` directory. A new source does not need another staging rule.

### 6. Add benchmark tasks

Add two tasks and their fixtures to `benchmarks/skills/tasks.jsonl`. Write each prompt as a user would, without the skill name. In `requiredReferences`, list the references that the task needs. In `allowedReferences`, list every reference that an agent may read for it.

In `benchmarks/skills/config.json`, add the bundle to the `all-bundles` condition and the source to the `upstream-layout` condition. Then run the tasks as `benchmarks/skills/README.md` describes. A run that loads the bundle but skips the required references shows that the router needs a "Start here" line for that task.

## Generate and check

Run:

```sh
bun run sync
bun run check
uv run --managed-python --script scripts/validate.py
git diff --check
actionlint .github/workflows/*.yml
```

Run `bun run sync` a second time. The second run must produce the same files as the first run. Review the complete generated diff, including deleted files and moved references.

Check these results before commit:

- `skills/<name>/SKILL.md` is the only `SKILL.md` in the package.
- Every workflow in `upstreams.json` has a router link.
- All local Markdown links resolve after the move.
- Required scripts keep their executable mode.
- Each generated Markdown file starts with `<!-- Modified by Flow Copilot from <source>. -->`. The notice names the source repository and no revision. The frontmatter `upstream` field, `NOTICE.md`, and `upstreams.json` hold the exact commit SHA.
- `NOTICE.md` names the source license and describes the modifications.
- The router stays within the Agent Skills size limit.

## Routine updates

After an adapter exists, `bun run sync -- --update` handles routine upstream changes. It discovers added and removed skill directories, regenerates the workflow list, copies references and scripts, and updates revision data.

Manual work is required when an upstream repository changes its directory layout, link form, license, or router text used by a guarded transformation. Fix the adapter and its checks. Do not weaken a guard only to make the update pass.

## Commit and release

Use a scoped Conventional Commit. Examples:

```text
feat(example): add combined upstream skill
fix(example): adapt to upstream link layout
chore(skills): sync upstream sources
```

Push changes through a pull request. The scheduled workflow updates `automation/sync-upstream-skills` and opens the pull request with `SKILLS_SYNC_TOKEN`. It never merges the pull request.

## Expo source

Expo imports `plugins/expo/skills`. The adapter uses the skill directory README tables as the router and requires the index to match the discovered skills. It preserves helper scripts, standalone supporting files, and MIT license notices. Plugin metadata, hooks, and other plugin directories are excluded. Run `bun run sync -- --update --only expo` to update this source without updating the other collections.

## Clerk source

Clerk imports a subset of `skills/` from `clerk/skills`. Upstream keeps all skills in one flat directory. The `clerkSections` constant in `scripts/sync-upstreams.ts` lists each bundled skill under its router section, and `clerkExcluded` lists each skill that is not bundled. The sync stops when Clerk adds a skill that neither constant lists, or removes a listed skill. To bundle another Clerk skill, move it from `clerkExcluded` to a section and run `bun run sync -- --update --only clerk`.

The upstream `clerk` router is not imported as a workflow. The generated router keeps its version table and lists the skills this bundle excludes. Evaluation fixtures and starter templates are not imported because no imported instruction reads them. Backend API scripts move to `scripts/clerk-backend-api/` and keep their executable mode.

The repository has no standalone LICENSE file. Its README and Codex plugin metadata declare MIT; the plugin metadata is retained under `licenses/`.

## Multiple sources in one bundle

The `software-mansion` and `callstack` manifest entries both set `"bundle": "react-native"`. Each retains its repository, revision, and workflow list. The checker uses `bundle` as the output directory when present.

The React Native adapter discovers every `SKILL.md` recursively under each source's `skills/` directory. It preserves each source tree under `references/<source>/`, converts entry files to `index.md`, and rewrites local entry-file references. It rejects filename collisions before replacing the package. Agent UI metadata is excluded; other supporting files are preserved. No helper scripts are currently present in these sources; any future scripts remain within their source tree so their relative dependencies stay valid.

Both sources declare MIT. Callstack's license and copyright notice are copied. Software Mansion has no standalone license file; its plugin marketplace metadata, including the MIT declaration and author, is retained under `licenses/`.

To add another community, register a separate manifest entry with `bundle: react-native`, add it to the adapter's source list, and implement its license validation and attribution. Keep paths qualified by source. Update the router's source selection guidance and the checker. Do not merge files based only on an upstream skill name.

Run `bun run sync -- --update --only react-native` to update both sources together. The default sync and weekly workflow include this bundle. The `--only` option also accepts the other bundle names.

## Design engineering sources

The `emil-kowalski` and `jakub-krehel` manifest entries both set `"bundle": "design-engineering"`. The adapter shares `readSkillTree` and `writeSkillTree` with React Native: each source tree moves under `references/<source>/`, entry files become `index.md`, and agent UI metadata is excluded. The sync stops if either source adds a nested skill, because the router lists one flat directory per skill.

Skills whose upstream frontmatter sets `disable-model-invocation: true` are listed under an explicit-only heading in the router. The router also states that a former skill name, such as `better-colors`, refers to its `index.md` in the same source directory; Jakub Krehel's `better-interface` and `interface-review` depend on that to find their domain skills.

Both sources ship a standalone MIT LICENSE. The sync checks each copyright holder and copies both files under `licenses/`. Run `bun run sync -- --update --only design-engineering` to update both sources together.

## Clarity sources

The `pstack` and `matt-pocock` manifest entries both set `"bundle": "clarity"`. The `clarityImports` constant in `scripts/sync-upstreams.ts` names the imported skills and their source roots: `pstack/skills` in `cursor/plugins`, and `skills/productivity` in `mattpocock/skills`. `readSkillTree` imports only those skill directories. Each source keeps its own directory under `references/`.

The router sets the Flow Copilot invocation policy. The constant also records the upstream invocation of each skill: Claude `disable-model-invocation` and, when the skill has `agents/openai.yaml`, Codex `policy.allow_implicit_invocation`. The sync stops when the two upstream flags disagree, or when one differs from the recorded value. Review the router policy, then update the record.

The router defines its own `Writing the reply` section in `scripts/sync-upstreams.ts`. Routine chat defaults to a short direct answer. Requested detail, evidence distinctions, risks, and verification limits remain required. Narrow how and why questions do not trigger a full investigation. The router's `Comments` section is the local constant `clarityCommentRules`. It keeps the text of the `Comments` section that an earlier pstack `poteto-mode/SKILL.md` had. Upstream removed that section. The generator also writes the Codex metadata in `agents/openai.yaml`.

Both sources ship a standalone MIT LICENSE. The sync checks each copyright holder and copies both files under `licenses/`. The upstream template link `[PR #123](url)` in `why/references/synthesizer-prompt.md` is a placeholder, so `.lycheeignore` excludes it. Run `bun run sync -- --update --only clarity` to update both sources together.

## Agent Surf sources

The `agent-browser`, `agent-device`, and `agent-desktop` manifest entries set `"bundle": "agent-surf"`. The adapter uses `readSkillTree` and `writeSkillTree`. Each source tree moves under `references/<source>/`, and entry files become `index.md`. The sync stops if a source adds a nested skill or loses its entry skill: `core`, `agent-device`, or `agent-desktop`.

agent-browser publishes only a discovery stub in `skills/agent-browser/SKILL.md`. Its guides are in `skill-data/`, so the adapter imports that directory. The stub tells agents to load guides with `agent-browser skills get core`. The sync stops when the stub no longer contains that command, because the router maps it to the bundled file. agent-desktop also loads its guides with `agent-desktop skills get`. The router tells agents to read the bundled file first and to run `skills get` only when a command fails on the installed version. Trigger runs showed that agents that ran `skills get` first often stopped when the CLI was not installed. The router maps each command to its bundled file. The upstream slack workflow does not link its supporting files, so the router links them. The sync stops when one of them is gone.

agent-browser and agent-desktop use Apache License 2.0. agent-device uses MIT. The sync checks each license and copies it under `licenses/`. The bundle license is `Apache-2.0 AND MIT`. The dogfood report template has placeholder screenshot paths, so `.lycheeignore` excludes them. Run `bun run sync -- --update --only agent-surf` to update the three sources together.

## gh-stack source

gh-stack imports the one skill in `skills/gh-stack` from `github/gh-stack`. The adapter writes its own router, because the upstream skill is long and covers every setup. The upstream `SKILL.md` becomes `references/gh-stack.md`, and its code paths to the bundled references become links.

`ghStackReferences` lists the bundled references, `stack-design` and `troubleshooting`. `ghStackExcluded` lists `commands`, because the router sends agents to `gh stack <command> --help`. The sync stops when upstream adds a file that neither constant lists, removes a listed file, adds another skill directory, or links a bundled reference to `commands.md` or `SKILL.md`.

The router repeats upstream text: the table of commands that do not prompt, the exit-code table and its recovery steps, the core loop, the lower-layer recipe, the sync and squash-merge behavior, the JSON fields `needsRebase` and `pr.state`, and the worktree rules. `ghStackGuards` holds that text. The sync collapses whitespace before it compares, so a rewrap passes. A changed word, row, or heading stops the sync. Each table guard ends with the text after the table, so an added row also stops it. Review the router against the new upstream text, then update the guard.

The upstream LICENSE is MIT. The sync checks the GitHub copyright line and copies the file to `licenses/`. Run `bun run sync -- --update --only gh-stack` to update this source.

## Repository validation

Run `bun run check` and `uv run --managed-python --script scripts/validate.py` to run every validation layer without fetching or regenerating skill sources. The Python script declares its pinned dependencies. `uv` installs them when it runs the script.

The reference implementation is pinned to an exact `agentskills/agentskills` commit. `scripts/validate.py` calls `skills_ref.validate` for each bundle, then checks optional field types against the published specification. It reports all bundle errors and returns a nonzero exit code on failure, including an empty skill collection or a missing root entry file.

`scripts/check.ts` adds repository rules: one root entry file per bundle, at most 500 lines, manifest routes, source-specific provenance and license checks. Lychee checks local Markdown links. `mise.toml` defines Bun, Node.js, uv, and Lychee. These are separate from standards compliance. This does not verify external URLs, execute imported helper scripts, or evaluate the accuracy or safety of imported instructions. Deep reference paths are permitted by the checker; the specification recommends keeping reference chains shallow.

Both `.github/workflows/validate.yml` and the sync workflow run all validation commands. `validate.yml` also runs `bun run check:reach`, which fails when no path from a bundle's `SKILL.md` reaches a reference. The sync workflow skips it, so a sync that adds an unreachable reference still opens its pull request, and `validate.yml` fails on that pull request. To update the reference validator, review its changes, update the pinned commit and dependency versions, and run the full suite. Do not change the pin automatically during source sync.
