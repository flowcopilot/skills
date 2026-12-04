---
name: ax
description: Load this skill before you read or change code in a project whose package.json lists @ax-llm/ax. Covers signatures, structured generation, agents, model providers, MCP, flows, optimization, and refinement.
license: Apache-2.0
metadata:
  author: flowcopilot
  upstream: ax-llm/ax@7f246d26619854097c66e05f59a89b58408fab04
  upstream_version: "25.4.18"
---

<!-- Modified by Flow Copilot from ax-llm/ax. -->

# Ax

Use the installed `@ax-llm/ax` package and its types as the source of truth. Read only the references that match the task. A former `ax-*` skill name now refers to its file below. Do not expect separate Ax skills to be installed.

## Start here

Read the matching reference before you edit code. This file only lists the references. The API details and rules are in them. All paths in this file are relative to the folder that contains this SKILL.md.

- Signature fields: types, value constraints, optional fields, string syntax, or the builder: [ax-signature](references/ax-signature.md).
- Running a generator with `ax()`, `forward()`, streaming, or assertions: [ax-gen](references/ax-gen.md).
- Providers and models: [ax-ai](references/ax-ai.md).
- Agents and tools: [ax-agent](references/ax-agent.md). With MCP tools, also read [ax-mcp](references/ax-mcp.md).
- Several candidates, best-of-N, or a reward or score function: [ax-refine](references/ax-refine.md).
- Workflows of several steps: [ax-flow](references/ax-flow.md).
- Prompt optimization: [ax-gepa](references/ax-gepa.md). Agent tuning and evaluation: [ax-agent-optimize](references/ax-agent-optimize.md).
- No line above fits: [ax-llm](references/ax-llm.md), which maps every guide.

## Other workflows

- [ax-agent-context](references/ax-agent-context.md): This skill helps an LLM pick the right AxAgent context tool for a job - contextMap for recurring corpora, contextPolicy presets for within-run trajectory compaction, agent.optimize for offline GEPA instruction/demo tuning, agent.playbook for an evolving context playbook (offline evolve + online update), and recall/memories + skills for per-turn retrieval. Use when the user asks "which context feature should I use", confuses contextMap with contextPolicy or memory, or wants a decision guide for long-context agents. For contextPolicy/contextMap codegen use ax-agent-rlm; for recall/skills use ax-agent-memory-skills; for agent.optimize or agent.playbook use ax-agent-optimize.
- [ax-agent-memory-skills](references/ax-agent-memory-skills.md): This skill helps an LLM generate correct AxAgent memory retrieval, context-map, and dynamic skill-loading code using @ax-llm/ax. Use when the user asks about contextMap, AxAgentContextMap, onMemoriesSearch, memoriesCatalog, recall(...), inputs.memories, onLoadedMemories, onUsedMemories, onSkillsSearch, skillsCatalog, AxAgentCatalogSkill, discover({ skills }), onLoadedSkills, onUsedSkills, preloaded skills, preloading memories at forward time, relevanceRanking hints, loaded memory/skill IDs, or carrying memories across forward() calls.
- [ax-agent-observability](references/ax-agent-observability.md): This skill helps an LLM generate correct AxAgent observability code using @ax-llm/ax. Use when the user asks about axGlobals.onUsage, usageContext, centralized or multi-tenant usage accounting, actorTurnCallback, onContextEvent, agentStatusCallback, onFunctionCall, reportSuccess, reportFailure, getChatLog(), getUsage(), resetUsage(), debug traces, progress updates, or telemetry for AxAgent runs.
- [ax-agent-rlm](references/ax-agent-rlm.md): This skill helps an LLM generate correct AxAgent RLM/runtime code using @ax-llm/ax. Use when the user asks about RLM code execution, AxJSRuntime, contextFields, contextPolicy, liveRuntimeState, promptLevel, stage prompt controls, executorModelPolicy, maxRuntimeChars, agent.test(...), llmQuery(...), recursionOptions, or long-running agent runtime behavior.
- [ax-audio](references/ax-audio.md): This skill helps an LLM generate correct audio code with @ax-llm/ax. Use when the user asks about ai.transcribe(), ai.speak(), signature audio inputs or outputs, agent audio behavior, .chat() conversational audio, OpenAI audio or realtime models, Gemini Live native audio, Grok Voice Agent models, voices, formats, transcripts, or how audio fits with structured outputs.
- [ax-event-runtime](references/ax-event-runtime.md): Use AxEventRuntime to ingest events, explicitly wake or resume AxGen, AxAgent, and AxFlow, persist state and results, and route outputs safely.
- [ax-playbook](references/ax-playbook.md): This skill helps an LLM generate correct playbook code using @ax-llm/ax. Use when the user asks about playbook(), AxPlaybook, context playbooks, evolving context, ACE / Agentic Context Engineering, agent.playbook(), or growing/applying task knowledge offline and online with evolve() and update().
- [ax-typesafe](references/ax-typesafe.md): Use Typesafe Jev models with @ax-llm/ax in TypeScript. Covers images, box outputs, and boolean/class/rubric score signatures with decision evidence, value descriptions, provider trueThreshold, native Noul/Choice/Score questions, structured criteria, probability-based decisions, and explicit hybrid generation.

## Common rules

- Prefer the factory APIs used by the selected reference.
- Match examples to the installed package version. Check package exports and type declarations when they differ from a reference.
- Load more than one reference when a task crosses Ax subsystems. For example, an agent with MCP tools needs both the agent and MCP references.
- Verify code with the target repository's typecheck and relevant tests.
