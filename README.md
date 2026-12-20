# Flow Copilot skills

Agent skills maintained by Flow Copilot.

## Available skills

- [`agent-surf`](skills/agent-surf/SKILL.md): Drive browsers, phones, simulators, emulators, and desktop apps with the agent-browser, agent-device, and agent-desktop CLIs.
- [`ax`](skills/ax/SKILL.md): Build and operate TypeScript LLM applications with `@ax-llm/ax` through one progressively disclosed skill.
- [`clarity`](skills/clarity/SKILL.md): Write clear text for people and agents, with pstack and Matt Pocock writing skills.
- [`clerk`](skills/clerk/SKILL.md): Add, configure, and operate Clerk authentication, organizations, billing, and webhooks through one progressively disclosed skill.
- [`cloudflare`](skills/cloudflare/SKILL.md): Choose, build, review, and operate Cloudflare products through one progressively disclosed skill.
- [`convex`](skills/convex/SKILL.md): Build, review, test, secure, migrate, and operate Convex backends through one progressively disclosed skill.
- [`design-engineering`](skills/design-engineering/SKILL.md): Design, build, and review polished interfaces with Emil Kowalski's motion skills and Jakub Krehel's interface skills.

- [`expo`](skills/expo/SKILL.md): Build, debug, upgrade, and deploy Expo apps and operate EAS through one progressively disclosed skill.

- [`gh-stack`](skills/gh-stack/SKILL.md): Create, update, and merge stacked pull requests with the `gh stack` GitHub CLI extension.

- [`react-native`](skills/react-native/SKILL.md): Build, profile, upgrade, and migrate React Native apps with Software Mansion and Callstack community skills.

Each directory under `skills/` follows the [Agent Skills specification](https://agentskills.io/specification). Install the whole skill directory, not an individual file from `references/`.

## Sources

The `agent-surf` skill combines the skills of `vercel-labs/agent-browser`, `callstack/agent-device`, and `vercel-labs/agent-desktop`. Each CLI acts on one surface: web pages, mobile and TV devices, or desktop apps. The router selects the CLI by surface. It also maps each `skills get` command of agent-browser and agent-desktop to its bundled reference. The agent reads the bundled reference first and runs `skills get` only when a command fails on a newer installed version.

The `ax` skill combines the TypeScript skill set from `ax-llm/ax`. Its router selects focused references for providers, generation, agents, memory, MCP, workflows, optimization, and other Ax subsystems.

The `convex` skill combines the upstream `get-convex/agent-skills` collection into one skill. Its `SKILL.md` routes agents to focused reference files. This keeps one skill description in startup context instead of one description for each Convex workflow.

The `cloudflare` skill applies the same structure to the upstream `cloudflare/skills` collection. It keeps Cloudflare's product directory, detailed guides, and Turnstile scripts behind one entry file.

The `clerk` skill imports a selected subset of `clerk/skills`: every core and feature skill, the React and TanStack Start framework skills, and the Expo mobile skill. Other framework and native mobile skills are excluded until Flow Copilot uses them. The router keeps Clerk's SDK version table and names the excluded skills.

The `expo` skill tracks all skills in `expo/skills` under `plugins/expo/skills`. Its router uses that directory’s README index and preserves the framework and paid-service groups. Experimental skills in other plugins are outside this source.

The `gh-stack` skill imports the `gh-stack` skill from `github/gh-stack`. The upstream skill is written for every setup, so a shorter router replaces its entry file. The router keeps the commands that do not prompt, adopting existing branches, changes to a lower layer, sync after a squash merge, the exit codes that need an action, and worktrees. The upstream `SKILL.md`, the stack design guide, and the troubleshooting guide are references. The command reference is not imported, because `gh stack <command> --help` is the authority.

The `react-native` skill combines all skills from `software-mansion-labs/skills` and `callstackincubator/agent-skills`, including nested skills. Each source has its own reference directory and revision, so duplicate names such as `react-native-best-practices` remain separate. More community sources can join this bundle.

The `design-engineering` skill combines all skills from `emilkowalski/skills` and `jakubkrehel/skills`. Each source keeps its own reference directory and revision. The router separates the skills that were user-invoked upstream, so the agent loads them only on an explicit request.

The `clarity` skill imports selected skills from pstack in `cursor/plugins` (`unslop` and `technical-writing`) and from `mattpocock/skills` (`writing-for-agents`). The router sets which rules apply to text for people and to text for agents.

To apply `clarity` to every session, install it globally and add a pointer to your global agent instructions (`~/.claude/CLAUDE.md` and `~/.codex/AGENTS.md`):

```sh
npx skills add flowcopilot/skills --skill clarity --global
```

```text
Load the `clarity` skill before you write any output that is not code. Apply its reply rules and `unslop` to all text that a human reads. Apply `technical-writing` to docs, PRs, commits, and explanations of how code works or why a bug occurs. Apply `writing-for-agents` to skills, `AGENTS.md`, `CLAUDE.md`, and `docs/agents/`.
```

See [`NOTICE.md`](NOTICE.md) for the upstream revision and modification notice.
See [`DEVELOPMENT.md`](DEVELOPMENT.md) to add another upstream skill source.

## Updates

Run `bun run sync` to regenerate the combined skills at the revisions pinned in `upstreams.json`. Run `bun run sync -- --update` to move every source to its latest upstream commit. Add `--only <bundle>` to limit either command to one bundle. Use `bun run sync -- --update --only expo` to update Expo alone, `bun run sync -- --update --only react-native` to update both React Native sources together, `bun run sync -- --update --only design-engineering` to update both design engineering sources, `bun run sync -- --update --only clarity` to update both clarity sources, or `bun run sync -- --update --only agent-surf` to update the three agent-surf sources. Then run the validation commands below.

The weekly GitHub Action runs the same commands. When upstream content changes, it updates `automation/sync-upstream-skills`. It opens a pull request when the repository has a `SKILLS_SYNC_TOKEN` secret with Contents and Pull requests write access. The Flow Copilot organization currently blocks pull requests from the default `GITHUB_TOKEN`, so the Action otherwise provides a manual pull-request link in its run summary. The Action does not merge the pull request.

## Validation

Run the validation command with [uv](https://docs.astral.sh/uv/). It uses managed Python 3.11 or later.

```sh
bun run check
uv run --managed-python --script scripts/validate.py
```

The Python validation script declares its pinned dependencies. `uv` installs them when it runs the script. The script discovers every bundle under `skills/`, runs the [Agent Skills reference validator](https://agentskills.io/specification#validation), and checks frontmatter field types. `bun run check` covers workflow routes, source attribution, licenses, bundled script paths, and source separation. Lychee checks local Markdown links. `mise.toml` defines these toolchains and pins Node.js 26.15.0 for bundled Node scripts.

Validation runs on pull requests, pushes to `main`, and after the weekly sync. Format validation does not test instruction accuracy or agent output quality. The 500-line limit and one entry file per bundle are repository rules; reference depth and token budgets remain authoring guidance.

## License

This repository's scripts, benchmarks, and original documentation are licensed under the [Apache 2.0-NC License](LICENSE). Generated skill bundles under `skills/` retain the upstream licenses declared in each bundle's `SKILL.md` and listed in [NOTICE.md](NOTICE.md).
