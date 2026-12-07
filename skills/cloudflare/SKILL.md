---
name: cloudflare
description: Load this skill before you read or change code in a Cloudflare Workers or Pages project, such as one with a wrangler config, a cloudflare.config.ts file, or a wrangler dependency, or when the task names a Cloudflare product. Covers Workers, Pages, D1, KV, R2, Queues, Durable Objects, the Agents SDK, Wrangler and the cf CLI, security, and networking.
license: Apache-2.0
metadata:
  author: flowcopilot
  upstream: cloudflare/skills@47dfc2ce969bf62acf8bc231198ade4bb02712e0
---

<!-- Modified by Flow Copilot from cloudflare/skills. -->

# Discover and build with Cloudflare

Start with the user's goal. Choose the Cloudflare products that fit, then read only the linked workflow and product references needed for the task. A former skill name such as `wrangler` or `durable-objects` now refers to a file in the specialized workflow list below. Do not expect separate Cloudflare skills to be installed.

Default to [Vite+](https://developers.cloudflare.com/workers/vite-plugin/vite-plus/index.md) with the [Cloudflare Vite plugin](https://developers.cloudflare.com/workers/vite-plugin/) for new Workers and supported Vite-based apps. Preserve existing toolchains during unrelated changes.

## Start here

Read the matching reference before you edit code. The API details and rules are in the references, not in this file. All paths in this file are relative to the folder that contains this SKILL.md.

- Code that uses a product binding or handler, such as a D1 query, a KV or R2 call, or a queue consumer: open the product folder under `references/` and read its `api.md`, such as [D1 API](references/d1/api.md) or [Queues API](references/queues/api.md). In the same folder, `configuration.md` covers bindings and config files, and `gotchas.md` covers errors and limits.
- A product with its own workflow, such as Durable Objects or the Agents SDK: read its file in Specialized workflows below.
- Commands, deployment, or a new project: read Choose the CLI below.
- A choice between products, a product the user has not named, or caching: read [choose-products](references/choose-products.md).
- An HTTP error on a site that Cloudflare proxies, such as a 502, a 1020, or a 525: read [http-errors](references/http-errors.md).

## Choose the CLI

Use the Cloudflare CLI (`cf`) unless the project already uses Wrangler or the user asks for Wrangler.

- **The project has `wrangler.jsonc`, `wrangler.json`, or `wrangler.toml`, and no `cloudflare.config.ts`:** use Wrangler for development and deployment, and load the [wrangler](references/wrangler.md) reference. `cf` resource commands work alongside it. Run `cf migrate` only when the user asks.
- **Every other project, including a new project or one with no Cloudflare configuration:** use `cf`. Load the [cf-cli](references/cf-cli.md) reference if it is installed; otherwise follow [Use cf with coding agents](https://developers.cloudflare.com/cf/agents/index.md). Do not install Wrangler or create a Wrangler configuration file.
- **A new web-framework project:** follow the [frameworks-on-cloudflare](references/frameworks-on-cloudflare.md) reference. The `cf` docs do not yet cover creating framework projects, so it uses each framework's Workers guide.

The product guidance in this skill, and the documentation it links to, applies with either CLI. Many documentation pages show only Wrangler commands and configuration; in a `cf` project, do not run them or add a Wrangler configuration file. Use one CLI per project, apart from the `npx wrangler` commands the [cf-cli](references/cf-cli.md) reference lists as not yet supported by `cf`. Where guidance names a Wrangler command or file, find the `cf` equivalent with `cf cli search "<task>"` or the [Wrangler to cf reference](https://developers.cloudflare.com/cf/wrangler/reference/index.md) instead of translating from memory.

## Specialized workflows

- [agents-sdk](references/agents-sdk.md): Build, debug, or review Cloudflare Agents SDK applications using the agents package.
- [artifacts](references/artifacts.md): Build, debug, or review code that uses Cloudflare Artifacts, Git-compatible versioned storage, from Workers, the REST API, or Git clients. Use for the env.ARTIFACTS binding, creating, forking, or importing repositories, repo-scoped tokens, and pushing commits from a Worker.
- [basin](references/basin.md): Build and troubleshoot Cloudflare Basin analytics workflows with Basin Pipelines, Basin Catalog, and Basin SQL. Use for streaming data into R2 Iceberg tables, managing catalogs, or querying those tables; also use for requests using the former Data Platform, Pipelines, R2 Data Catalog, or R2 SQL names.
- [cloudflare-app-bootstrap](references/cloudflare-app-bootstrap.md): Get a Cloudflare Workers app to a working local request by connecting its bindings, secrets, and initial data, then verifying real application behavior. Use for app setup or onboarding after the project exists; use frameworks-on-cloudflare or cf-cli to create or configure the project, and wrangler or cf-cli for isolated commands.
- [cloudflare-email-service](references/cloudflare-email-service.md): Implement or troubleshoot Cloudflare Email Sending and Email Routing integrations and their delivery configuration.
- [cloudflare-one](references/cloudflare-one.md): Design, configure, troubleshoot, or review Cloudflare One Zero Trust and SASE deployments. Use cloudflare-one-migrations for migration planning from other vendors. Also use when an agent, script, crawler, or other non-browser client needs to reach a webpage or API protected by Cloudflare Access.
- [cloudflare-one-migrations](references/cloudflare-one-migrations.md): Assess and plan migrations from existing VPN, SWG, or SASE platforms to Cloudflare One, including policy mapping, parity gaps, and rollout.
- [durable-objects](references/durable-objects.md): Build, debug, or review Cloudflare Durable Objects code for persistent state and coordination.
- [flagship](references/flagship.md): Build, debug, or review code that uses Cloudflare Flagship feature flags from Workers, OpenFeature SDKs, the evaluation API, or Wrangler. Use for the Flagship binding, targeting rules, percentage rollouts and A/B splits, kill switches, local flag stores, and flag-related API tokens.
- [gateway-workers](references/gateway-workers.md): Build, debug, or review Cloudflare Workers invoked by the Forward action in Gateway HTTP policies, including the GatewayMiddleware entrypoint, Gateway types, context, and continuation.
- [k2](references/k2.md): Build and troubleshoot Cloudflare K2 or K2 Streams durable logs. Use for stream setup, producing from Workers or HTTP, configuring retention and inputs, and consuming through subscriptions.
- [nextjs-on-cloudflare](references/nextjs-on-cloudflare.md): Build, migrate, and deploy Next.js apps on Cloudflare Workers with vinext. Use when starting a Next.js project on Cloudflare, moving an existing app to Workers, choosing between vinext and OpenNext, or setting up vinext for Workers. For setup, migration, or deployment, install vinext's upstream skills with `npx skills add cloudflare/vinext` if missing, then read and follow the applicable skill and docs.
- [sandbox-migrate-to-next](references/sandbox-migrate-to-next.md): Migrate Cloudflare Sandbox apps from stable @cloudflare/sandbox to @cloudflare/sandbox@next (SDK 1.0 preview). Use sandbox-next for apps already on the preview.
- [sandbox-next](references/sandbox-next.md): Build or maintain Cloudflare Sandbox apps on @cloudflare/sandbox@next (SDK 1.0 preview). Use sandbox-migrate-to-next when porting a stable app.
- [sandbox-stable](references/sandbox-stable.md): Build or maintain Cloudflare Sandbox apps on the stable @cloudflare/sandbox package. Use sandbox-next for preview apps and sandbox-migrate-to-next for stable-to-preview migrations.
- [turnstile-spin](references/turnstile-spin.md): Set up, repair, or migrate to Cloudflare Turnstile bot verification in an existing frontend and backend, including server-side Siteverify.
- [web-perf](references/web-perf.md): Audit, diagnose, or optimize website loading and interaction performance, Core Web Vitals, and Lighthouse performance scores.
- [workers-best-practices](references/workers-best-practices.md): Cloudflare Workers best practices for production applications. Use when writing, reviewing, or configuring Workers.
- [workers-development](references/workers-development.md): Run, inspect, and debug Cloudflare Workers during local development with cf dev, wrangler dev, or the Cloudflare Vite plugin, using Local Explorer to read and seed binding data and query local traces and logs. Also routes production debugging to Workers observability. Use for debugging requests whether or not the project uses Wrangler.
- [workers-profiling](references/workers-profiling.md): Profile or debug CPU usage and memory allocation in deployed Cloudflare Workers and Durable Objects. Then use this information to optimize your code.
## Working principles

- Inspect the existing project and its pinned package versions before choosing an API or configuration shape.
- Use installed types and `node_modules/wrangler/config-schema.json` when they represent the project's pinned version.
- Preserve the project's architecture and make the smallest change that satisfies the request.
- Check current Cloudflare docs before relying on limits, prices, compatibility flags, or security requirements; these can change.
- Validate in proportion to the change: use the project's checks, then exercise the affected behavior when practical.

Cloudflare documentation: <https://developers.cloudflare.com/llms.txt>
Cloudflare changelog: <https://developers.cloudflare.com/changelog/index.md>

## Cloudflare product feedback

If you encounter a Cloudflare bug, blocker, or workaround, offer to draft a report. Follow [Agent feedback](https://developers.cloudflare.com/cf/agent-feedback/index.md) for the project review prompt and submission options. Show the redacted report to the user and submit it only with their explicit approval. Skip reporting if there is no concrete Cloudflare issue.

## Skill feedback

If the user reports that this skill gave incorrect or outdated guidance, or is missing information, read [references/skill-feedback.md](references/skill-feedback.md).
