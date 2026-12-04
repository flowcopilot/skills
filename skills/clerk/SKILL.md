---
name: clerk
description: Load this skill before you read or change code in a project whose package.json lists @clerk packages, or when the task names Clerk. Covers sign-in, protected routes, sessions, organizations, billing, webhooks, the Clerk CLI and Backend API, user migration from other auth providers, and auth tests.
license: MIT
metadata:
  author: flowcopilot
  upstream: clerk/skills@0a5a49e6fe3d57c34d307a17e0f711ccd63fb409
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

## Start here

Read the matching reference before you edit code. This file only lists the references. The API details and rules are in them. All paths in this file are relative to the folder that contains this SKILL.md.

- Find the framework package in `package.json` and read its reference. `@clerk/react` or `@clerk/clerk-react`: [clerk-react-patterns](references/clerk-react-patterns.md). `@clerk/tanstack-react-start`: [clerk-tanstack-patterns](references/clerk-tanstack-patterns.md). `@clerk/expo` or `@clerk/clerk-expo`: [clerk-expo](references/clerk-expo.md).
- Each framework reference has a table of topic files, such as `protected-routes.md` for a route guard. Read the topic file for the task too.
- Webhooks: [clerk-webhooks](references/clerk-webhooks.md), then [frameworks](references/clerk-webhooks/frameworks.md) for the handler of the server framework.
- Custom sign-in screens or appearance: [clerk-custom-ui](references/clerk-custom-ui.md). Organizations and roles: [clerk-orgs](references/clerk-orgs.md). Billing: [clerk-billing](references/clerk-billing.md). Auth tests: [clerk-testing](references/clerk-testing.md). Users from another auth provider: [clerk-migrate](references/clerk-migrate.md). A new Clerk setup: [clerk-setup](references/clerk-setup.md).

## Workflows

### Core

- [clerk-backend-api](references/clerk-backend-api.md): Clerk Backend REST API explorer and executor. Browse tags, inspect endpoint schemas, and execute authenticated requests. Use when listing users, managing organizations, or calling any Clerk API endpoint.
- [clerk-cli](references/clerk-cli.md): Operate the Clerk CLI (`clerk` binary) for authentication, user/org/session management, impersonation, local webhook testing, deploy verification, instance config, security audits, Application Logs, env keys, feature toggles, and any Clerk Backend, Platform, or Frontend API call. Use when the user mentions Clerk management tasks, "list clerk users", "impersonate a user", "test webhooks locally", "enable orgs", "enable billing", "clerk security", "harden my Clerk instance", "clerk env pull", "clerk doctor", "clerk deploy", "clerk api", "clerk logs", "check the logs", "application logs", "why did this sign-in fail", "debug a sign-up", "what happened to this user", or any ad-hoc Clerk API request. Prefer the CLI over raw HTTP: it handles auth, key resolution, app/instance targeting, and formatting automatically.
- [clerk-custom-ui](references/clerk-custom-ui.md): Custom authentication flows and component appearance - hooks (useSignIn, useSignUp), themes, colors, fonts, CSS. Use for custom sign-in/sign-up flows, appearance styling, visual customization, branding.
- [clerk-migrate](references/clerk-migrate.md): Migrate users into Clerk from another auth provider, or between Clerk instances, using the `clerk migrate` command family. Use when the user says "migrate my users to Clerk", "import users from Auth0 / Supabase / Firebase / Auth.js / Better Auth / WorkOS", "export my users", "move users from development to production", "undo the import", or hands over a user export file (JSON or CSV) and asks what to do with it. Covers exporting from the auth platform, choosing a source, writing one for a platform with no built-in, checking and running the import, inspecting runs, and undoing one. Don't use for adding Clerk to an app (use clerk-setup) or for general CLI tasks (use clerk-cli).
- [clerk-setup](references/clerk-setup.md): Set up Clerk authentication in any project with the Clerk plugin, the Clerk CLI, and official framework quickstarts. Use when adding Clerk, initializing Clerk, scaffolding a new app with Clerk, or migrating an existing authentication system to Clerk.

### Features

- [clerk-billing](references/clerk-billing.md): Clerk Billing for subscription management - render Clerk's PricingTable and in-app checkout drawer, configure subscription plans, seat-limit plans for B2B, feature entitlements with has(), and billing webhooks. Use for SaaS monetization, plan gating, checkout flows, trials, invoicing, and subscription lifecycle management.
- [clerk-orgs](references/clerk-orgs.md): Clerk Organizations for B2B and multi-tenant apps - org switching, roles and permissions, verified domains, and enterprise SSO. Use for team workspaces, RBAC, org-scoped routing, member management. Also load this when a project treats teams, workspaces, tenants, or companies as its customers - shared accounts, inviting teammates, per-seat pricing, per-company data isolation - even when the words "organization" or "B2B" are never used.
- [clerk-testing](references/clerk-testing.md): E2E testing for Clerk apps. Use with Playwright or Cypress for auth flow tests.
- [clerk-webhooks](references/clerk-webhooks.md): Clerk webhooks for real-time events and data syncing. Verify with verifyWebhook from the framework-specific package. Handle user, session, organization, billing, and payment events. Build event-driven features like database sync, notifications, and integrations.

### Frameworks

- [clerk-react-patterns](references/clerk-react-patterns.md): React SPA auth patterns with @clerk/react for Vite/CRA - ClerkProvider setup, useAuth/useUser/useClerk hooks, React Router protected routes, custom sign-in flows. Triggers on: Vite Clerk setup, React Router auth, useAuth hook, protected route, custom sign-in form React.
- [clerk-tanstack-patterns](references/clerk-tanstack-patterns.md): TanStack React Start auth patterns with @clerk/tanstack-react-start - createServerFn, beforeLoad guards, loaders, Vite plugin, server middleware. Triggers on: TanStack auth, createServerFn clerk, beforeLoad protection, TanStack Start middleware.

### Mobile

- [clerk-expo](references/clerk-expo.md): Add Clerk authentication to Expo and React Native apps using @clerk/expo. Use for Expo setup, prebuilt native components (AuthView, UserButton), custom sign-in/sign-up flows (email, password, SMS/phone OTP, MFA), OAuth/SSO, native Google/Apple sign-in, Expo Router protected routes, biometrics, and push notifications. Do not use for native Swift/iOS, native Android/Kotlin, or web-only framework projects.

## Common rules

- Treat the installed `@clerk/*` packages, their type declarations, and current Clerk documentation as the source of truth when a reference differs.
- Load more than one reference when a task crosses areas. For example, B2B billing needs both the organizations and billing references.
- Confirm before any write to a Clerk instance, and never use production keys for tests.
