---
name: "setup-pstack"
description: "Inspect Pstack capabilities and explain model, delegation, and validation settings in the current Codex environment. Change configuration only when requested."
---

On resource hosts, select the target skill’s owning package from the current catalog or supported explicit selector before reading a cross-skill link; retain its provided authority and resource identifier.

Read [the Codex execution contract](../pstack/CODEX.md) before this workflow. It defines supported tools, bounded delegation, shared-checkout ownership, validation, and authorization. Use only capabilities exposed in this session.

# Setup pstack

Report what this Codex session can actually do. This workflow is read-only by default.

## Inspect capabilities

1. Read the shared Codex contract and applicable project instructions. Locate installed Pstack through the current skill catalog or supported explicit selector, not a guessed cache path. When diagnosing discovery, compare the inventory with invocation metadata: 59 packaged skills, 57 permitting implicit invocation, and explicit-only `setup-pstack` and `automate-me`. Report the catalog type and any pagination or truncation; do not treat those two omissions from an implicit-use catalog as missing files.
2. Inspect the current tool catalog for native delegation, agent status and messages, repository access, browser or app control, connectors, and scheduling. Name unavailable capabilities explicitly.
3. Read relevant existing project configuration only when it changes the answer. Do not scan credentials, unrelated chats, or private application databases.
4. Determine available model overrides only from the live tool schema or runtime model catalog for this account. Use official documentation to interpret supported settings, not to infer availability. Do not infer model availability from a marketing name, alter a model identifier, or probe unsupported values by spawning agents.

## Report defaults

The shared contract permits GPT-6.1 Terra, GPT-6.1 Sol and GPT-6 Astra at High or Extra High; Max requires an explicit request. Role defaults are Terra Extra High for bounded research, Sol Extra High for implementation and complex code investigation, Astra High for complex coordination, and Astra Extra High for substantial or high-risk independent review. Apply the shared contract's risk-based escalation, supported fallback and verified-inheritance rules. Report known resolved parent and child settings; do not treat unknown inheritance as compliant. The plugin cannot switch the running parent or enforce runtime settings through manifest metadata. Arena's GPT-family judge is independent review, not cross-family model diversity; report a skipped judge.

Explain both the host's actual limit and Pstack's ceiling of four concurrent subagents across the tree. Batch required skill coverage within the lower limit, and reuse an owner for a coherent follow-up when supported. A small task can run directly. Workers use the existing checkout with disjoint write ownership; sequence overlapping work and report when required Git isolation is unavailable. The Pstack ceiling is guidance and does not change the host configuration.

Report any existing app harness or `verify-*` skill. If none exists and the user's task needs product proof, point to **create-verification-skill**. Do not generate one during a setup-only request.

Also inspect whether the project has a skill that runs a model checker, prover, or other formal verifier against named code. If none exists, offer [create-formal-verification-skill](../create-formal-verification-skill/SKILL.md) once as an optional next step. If one exists, compare its sync commit with changes to the covered code and mention [maintain-formal-verification-skill](../maintain-formal-verification-skill/SKILL.md) when relevant. Generate or maintain verification only when requested; declining the offer does not block setup.

When asked about the new media and formal workflows, inspect Statechart’s prerequisites (Bun or a supported Node, Java and TLC) and Ketchup Video’s available render/probe tools. A missing renderer is a capability limit, not permission to install global tools. Report packaged executables separately from successful runtime checks.

## Optional configuration change

Change configuration only when the user asks for it. First inspect the supported configuration schema and existing file. Prepare a minimal edit that preserves unrelated settings. For a Codex CLI host that supports custom agents, use the documented project configuration and role files only when requested. For a desktop host, use its supported controls or tool parameters. A Pstack prompt file is not a registered agent type.

Do not install or reinstall plugins, change the user's default model, enable experimental features, or overwrite global configuration as a setup side effect. Do not write a private per-role model file that Codex does not load.

Return a compact capability table with available, unavailable, or unverified values; effective model behavior; any applied authorized change; and any concrete next step. Do not claim a capability passed a runtime test when only its schema was inspected.
