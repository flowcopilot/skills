# Notices

## Ax skill

The files under `skills/ax/` derive from [ax-llm/ax](https://github.com/ax-llm/ax) revision `7f246d26619854097c66e05f59a89b58408fab04`, licensed under Apache License 2.0, retained in `skills/ax/licenses/ax-LICENSE`.

The imported revision is dated 2026-12-01. Flow Copilot combines the TypeScript skills into one Agent Skills package, replaces their top-level metadata with one router, moves each skill's instructions into a reference, moves shared reference files to `references/shared/` with adjusted links, and records the source package version.

## Convex skill

The files under `skills/convex/` derive from [get-convex/agent-skills](https://github.com/get-convex/agent-skills) revision `a4e8db88b6082753ddd6524066239b4919445d48`, licensed under Apache License 2.0, retained in `skills/convex/licenses/convex-LICENSE`.

The imported revision is dated 2026-11-30. Flow Copilot combines the separate skills into one Agent Skills package, replaces top-level skill metadata with one router, moves capability instructions into references, and adjusts links for their new locations.

## Cloudflare skill

The files under `skills/cloudflare/` derive from [cloudflare/skills](https://github.com/cloudflare/skills) revision `2487fd59c1c1dea517350e38d0a80ec13e03ee30`, licensed under Apache License 2.0, retained in `skills/cloudflare/licenses/cloudflare-LICENSE`.

The imported revision is dated 2026-12-02. Flow Copilot combines the separate skills into one Agent Skills package, replaces top-level skill metadata with one router, moves specialized skill instructions into references, moves the router's product map and HTTP error guide into references, adjusts links for their new locations, and places bundled scripts under the combined skill.

## Expo skill

The files under `skills/expo/` derive from [expo/skills](https://github.com/expo/skills) revision `a857fb5364531d58c6e702b3398acfbf40bbaf4b`, licensed under the MIT License, retained in `skills/expo/LICENSE`. The animation reference also retains its upstream copyright notice in `skills/expo/references/expo-animation/LICENSE`.

The imported revision is dated 2026-12-01. Flow Copilot combines all skills from plugins/expo/skills into one Agent Skills package, uses the directory README index as the router, moves workflow instructions and supporting files into references, adjusts paths, and preserves helper scripts. It also updates feedback commands to use --message and corrects Observe event terminology and the MCP documentation link. Plugin metadata and hooks are not imported.

## React Native skill

Flow Copilot combines both collections into one skill, replaces skill entry filenames with index.md references, preserves source-specific directories and supporting files, and adjusts local entry-file links.

### Software Mansion

Imported from [software-mansion-labs/skills](https://github.com/software-mansion-labs/skills) revision `c8b363de4d580361a6f477184d43d742ae8b2f46`, dated 2026-11-24. The upstream plugin metadata declares MIT; the repository provides no standalone LICENSE file. Its declaration and author metadata are retained in `skills/react-native/licenses/software-mansion-marketplace.json`.

### Callstack

Imported from [callstackincubator/agent-skills](https://github.com/callstackincubator/agent-skills) revision `59e9d17446a248b21d86f078fcd0bd2d36db1ca4`, dated 2026-10-08. The upstream MIT license and copyright notice are retained in `skills/react-native/licenses/callstack-LICENSE`.

## Clerk skill

The files under `skills/clerk/` derive from [clerk/skills](https://github.com/clerk/skills) revision `0a5a49e6fe3d57c34d307a17e0f711ccd63fb409`, licensed under the MIT License. The upstream repository has no standalone LICENSE file; its plugin metadata declaring MIT is retained in `skills/clerk/licenses/clerk-plugin.json`.

The imported revision is dated 2026-11-25. Flow Copilot imports a selected subset of the skills: all core and feature skills, the React and TanStack Start framework skills, and the Expo mobile skill. It replaces the upstream router with one router that keeps its version table, moves skill instructions and supporting files into references, adjusts links and script paths, and links former skill names to their references. It also removes Cache Components default claims and directs subscription cancellation to the profile components. Evaluation fixtures, starter templates, and plugin metadata are not imported.

## Design Engineering skill

Flow Copilot combines both collections into one skill, replaces skill entry filenames with index.md references, groups user-invoked skills in the router, preserves source-specific directories and supporting files, and adjusts local entry-file links.

### Emil Kowalski

Imported from [emilkowalski/skills](https://github.com/emilkowalski/skills) revision `f2a50de0df80919bea4a498af1c7d2b38bce5ebf`, dated 2026-12-02. The upstream MIT license and copyright notice are retained in `skills/design-engineering/licenses/emil-kowalski-LICENSE`.

### Jakub Krehel

Imported from [jakubkrehel/skills](https://github.com/jakubkrehel/skills) revision `672ae44ace6aaed65b86cbb1e2fd6fbea0e79578`, dated 2026-11-18. The upstream MIT license and copyright notice are retained in `skills/design-engineering/licenses/jakub-krehel-LICENSE`.

## Clarity skill

Flow Copilot combines selected skills from both sources into one skill. It replaces skill entry filenames with index.md references, keeps each source in its own directory, and records each upstream invocation flag. The router defines local reply rules for concise chat, and keeps the comment rules from an earlier pstack `poteto-mode`.

### pstack

Imported from [cursor/plugins](https://github.com/cursor/plugins) revision `398a4386fc824cb5e5aa538b156fccc93c73857a`, dated 2026-12-01. It imports the `unslop` and `technical-writing` skills from `pstack/skills/`. The upstream MIT license and copyright notice are retained in `skills/clarity/licenses/pstack-LICENSE`.

### Matt Pocock

Imported from [mattpocock/skills](https://github.com/mattpocock/skills) revision `fe3b143d813e0d9f0b22531e4e4c5f239745d643`, dated 2026-11-30. It imports the `writing-for-agents` skills from `skills/productivity/`. The upstream MIT license and copyright notice are retained in `skills/clarity/licenses/matt-pocock-LICENSE`.

## Agent Surf skill

Flow Copilot combines the skills of agent-browser, agent-device, and agent-desktop into one skill. It replaces the agent-browser discovery stub with one router that maps each CLI guide command to its bundled reference, replaces skill entry filenames with index.md references, preserves source-specific directories and supporting files, and adjusts local entry-file links. It also corrects upstream examples that contradict the upstream reference: Electron tab IDs, a ref reused after navigation, the proxy region parser, the state encryption key and its .gitignore pattern, named sessions in the browser templates, and a saved state that the authentication template deleted before it saved a new one.

### agent-browser

Imported from [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) revision `1db5fe0ee5fb66edeed895fff9f562276d8329ee`, dated 2026-12-02, from its `skill-data/` directory. The upstream Apache License 2.0 is retained in `skills/agent-surf/licenses/agent-browser-LICENSE`.

### agent-device

Imported from [callstack/agent-device](https://github.com/callstack/agent-device) revision `86188448f4b08cca5e4d9034f503af1a56965806`, dated 2026-12-02, from its `skills/` directory. The upstream MIT license and copyright notice are retained in `skills/agent-surf/licenses/agent-device-LICENSE`.

### agent-desktop

Imported from [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) revision `3f4e8f8b438afd12dc7b64bc4786cb16983a3265`, dated 2026-12-01, from its `skills/` directory. The upstream Apache License 2.0 is retained in `skills/agent-surf/licenses/agent-desktop-LICENSE`.

## gh-stack skill

The files under `skills/gh-stack/` derive from [github/gh-stack](https://github.com/github/gh-stack) revision `80b6d6e910cc1b7eaa26b961d7721ade21084fed`, licensed under the MIT License, retained in `skills/gh-stack/licenses/gh-stack-LICENSE`.

The imported revision is dated 2026-11-16. Flow Copilot replaces the upstream skill entry with a shorter router that it writes itself, and moves the upstream `SKILL.md` into `references/gh-stack.md`. It imports the stack design and troubleshooting references, turns their code paths into links, and replaces the pointer to the command reference with `gh stack <command> --help`. The command reference is not imported.
