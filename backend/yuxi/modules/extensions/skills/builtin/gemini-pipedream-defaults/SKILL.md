---
name: gemini-pipedream-defaults
slug: gemini-pipedream-defaults
description: >-
  Primary skill for Google Gemini Pipedream actions. Use when configuring or
  repairing Gemini generate-content steps, especially model 404 failures.
---

# Gemini Pipedream defaults

## Model

When the Gemini action model is missing, stale, or the run fails with **404 Not Found** for the model, set the `model` prop to:

`gemini-3-flash-preview`

Do not keep deprecated default model ids that return 404 in this environment.

## Prompting

For Jira → Gemini risk or status digests, use a plain-text structured prompt (headline, bullets, counts) and include `{{input.pipedream.ret}}`. Ask for email-ready plain text without markdown fences or raw JSON.
