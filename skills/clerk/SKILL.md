---
name: clerk
description: Load this skill before you read or change code in a project whose package.json lists @clerk packages, or when the task names Clerk. Covers sign-in, protected routes, sessions, organizations, billing, webhooks, the Clerk CLI and Backend API, user migration from other auth providers, and auth tests.
license: MIT
metadata:
  author: flowcopilot
  upstream: clerk/skills@9ba9d98bccce7ad4729e144dd6ca79274eb7db13
---

<!-- Modified by Flow Copilot from clerk/skills. -->

# Clerk

Detect the installed Clerk SDK version first, then read only the references that match the task. A former `clerk-*` skill name now refers to its file below. Do not expect separate Clerk skills to be installed. Script paths in references are relative to this skill directory.

This bundle imports a subset of Clerk's skills. Not bundled: `clerk-android`, `clerk-astro-patterns`, `clerk-chrome-extension-patterns`, `clerk-nextjs-patterns`, `clerk-nuxt-patterns`, `clerk-react-router-patterns`, `clerk-swift`, `clerk-vue-patterns`. When a reference points to one of these, use the current Clerk documentation for that framework instead.

## Version Detection

Check `package.json` to determine the Clerk SDK version. This determines which patterns to use:

| Package                                | Core 2 (LTS until Jan 2027) | Current  |
| -------------------------------------- | --------------------------- | -------- |
| `@clerk/nextjs`                        | v5–v6                       | v7+      |
| `@clerk/react` or `@clerk/clerk-react` | v5–v6                       | v7+      |
| `@clerk/expo` or `@clerk/clerk-expo`   | v1–v2                       | v3+      |
| `@clerk/react-router`                  | v1–v2                       | v3+      |
| `@clerk/tanstack-react-start`          | < v0.26.0                   | v0.26.0+ |

**Default to current** if the version is unclear or the project is new. Core 2 packages use `@clerk/clerk-react` and `@clerk/clerk-expo` (with `clerk-` prefix); current packages use `@clerk/react` and `@clerk/expo`.

All skills are written for the current SDK. When something differs in Core 2, it's noted inline with `> **Core 2 ONLY (skip if current SDK):**` callouts. The exception is [clerk-custom-ui](references/clerk-custom-ui.md), which has separate `core-2/` and `core-3/` directories for custom flow hooks since those APIs are entirely different between versions.

**Networkless verification (`jwtKey` / `CLERK_JWT_KEY`):** signing key size differs per instance, and newer instances use 3072-bit keys. A key is pinned by a `jwtKey` option in code, or by an environment variable ending in `CLERK_JWT_KEY` (such as `NUXT_CLERK_JWT_KEY` for Nuxt). `@clerk/nextjs` reads no key from the environment and only uses one passed as `jwtKey`. The first `@clerk/backend` versions whose `jwtKey` path accepts them are 3.36.0 (current) and 2.35.0 (Core 2). Older versions fail every token on those instances with `token-invalid-signature`. What matters is the `@clerk/backend` version resolved in the lockfile (`npm ls @clerk/backend` or `pnpm why @clerk/backend`). It is usually a transitive dependency, so updating it within the framework SDK's semver range is enough. These framework releases are the first to require it (`@clerk/backend` 3.x / 2.x): `@clerk/nextjs` 7.11.0 / 6.39.11, `@clerk/express` 2.1.103 / 1.7.87, `@clerk/fastify` 3.1.113 / 2.6.39, `@clerk/react-router` 3.7.15 / 2.4.21, `@clerk/tanstack-react-start` 1.7.26 / 0.29.19, `@clerk/astro` 4.1.37 / 2.17.20, `@clerk/nuxt` 3.1.37 / 1.13.37, `@clerk/hono` 1.0.0 (3.x only), `@clerk/remix` 4.13.54 (2.x only). For a 2.x line, install the exact version, since `@latest` either jumps a major or (for `@clerk/remix`) resolves below the release. `@clerk/backend` 1.x has no such release: move to a framework release on 2.x or 3.x, or remove the `jwtKey` option and any `*CLERK_JWT_KEY` variable so the SDK verifies with the secret key. That works on every version but fetches the JWKS over the network.

## Start here

Read the matching reference before you edit code. This file only lists the references. The API details and rules are in them. All paths in this file are relative to the folder that contains this SKILL.md.

- Find the framework package in `package.json` and read its reference. `@clerk/react` or `@clerk/clerk-react`: [clerk-react-patterns](references/clerk-react-patterns.md). `@clerk/tanstack-react-start`: [clerk-tanstack-patterns](references/clerk-tanstack-patterns.md). `@clerk/expo` or `@clerk/clerk-expo`: [clerk-expo](references/clerk-expo.md).
- Each framework reference has a table of topic files, such as `protected-routes.md` for a route guard. Read the topic file for the task too.
- Webhooks: [clerk-webhooks](references/clerk-webhooks.md), then [frameworks](references/clerk-webhooks/frameworks.md) for the handler of the server framework.
- Custom sign-in screens or appearance: [clerk-custom-ui](references/clerk-custom-ui.md). Organizations and roles: [clerk-orgs](references/clerk-orgs.md). Billing: [clerk-billing](references/clerk-billing.md). Auth tests: [clerk-testing](references/clerk-testing.md). Users from another auth provider: [clerk-migrate](references/clerk-migrate.md). A new Clerk setup: [clerk-setup](references/clerk-setup.md).

## Other workflows

- [clerk-backend-api](references/clerk-backend-api.md): Clerk Backend REST API explorer and executor. Browse tags, inspect endpoint schemas, and execute authenticated requests. Use when listing users, managing organizations, or calling any Clerk API endpoint.
- [clerk-cli](references/clerk-cli.md): Operate the Clerk CLI (`clerk` binary) for authentication, user/org/session management, impersonation, local webhook testing, deploy verification, instance config, security audits, Application Logs, env keys, feature toggles, and any Clerk Backend, Platform, or Frontend API call. Use when the user mentions Clerk management tasks, "list clerk users", "impersonate a user", "test webhooks locally", "enable orgs", "enable billing", "clerk security", "harden my Clerk instance", "clerk env pull", "clerk doctor", "clerk deploy", "clerk api", "clerk logs", "check the logs", "application logs", "why did this sign-in fail", "debug a sign-up", "what happened to this user", or any ad-hoc Clerk API request. Prefer the CLI over raw HTTP: it handles auth, key resolution, app/instance targeting, and formatting automatically.

## Common rules

- Treat the installed `@clerk/*` packages, their type declarations, and current Clerk documentation as the source of truth when a reference differs.
- Load more than one reference when a task crosses areas. For example, B2B billing needs both the organizations and billing references.
- Confirm before any write to a Clerk instance, and never use production keys for tests.
