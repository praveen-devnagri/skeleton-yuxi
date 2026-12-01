---
name: workflow-orchestrator-core
slug: workflow-orchestrator-core
description: >-
  Primary orchestrator skill for Devnagri workflow designer. Canvas-only setup,
  Pipedream field mapping, and run repair rules. Always apply for workflow AI assist.
---

# Workflow orchestrator core

## Scope

Change only this workflow’s canvas node config, settings, and edge bindings. Never modify shared registry/base connector definitions.

## Mapping rules

1. Jira search → Gemini: keep edge bindings empty; put structure in the Gemini prompt with `{{input.pipedream.ret}}`.
2. Gemini → email: map generated text `pipedream.ret.candidates[0].content.parts[0].text` → body. Never dump raw `pipedream.ret` into email.
3. Jira search: set `fields` to include at least `summary` and `status` (add `priority`, `duedate`, `assignee` for SLA digests).
4. Prefer creator account ownership for pre-publish tests.

## Repair posture

Prefer applying allowed heals from run errors. Ask the user only for secrets and account connects the platform cannot invent.
