---
name: jira-sla-risk-digest
slug: jira-sla-risk-digest
description: >-
  Primary catalog skill for Schedule → Jira overdue issues → Gemini risk summary →
  email managers, with an optional follow-up Jira create. Use when building SLA
  breach or overdue digests. Prefer email-only when the user skips create-issue.
---

# Jira SLA / overdue risk digest

## Outcome

Managers get a concise overdue-risk email. Optionally open one follow-up Jira task when the user wants a tracked owner.

## Pipelines

**Email-only (default when user skips create):**

```
Schedule → Jira Search (JQL overdue/breached) → Gemini risk summary → Gmail/SES
```

Do **not** ask for `projectId` or `issueTypeId`. Remove or disconnect any Jira Create Issue node.

**Email + follow-up create (only if user opts in):**

```
Schedule → Jira Search → Gemini → Gmail
  → Jira Create Issue (follow-up)
```

Create Issue still needs a project + issue type (fixed ops project, or mapped from a search hit).

## Configuration

### Schedule

Weekdays 08:00 in the ops timezone (or hourly for P1-only queues).

### Jira search

All-projects example:

```
resolution = Unresolved AND duedate < now() ORDER BY priority DESC, duedate ASC
```

Set `fields` to `["summary","status","priority","duedate","assignee"]`. Leave bindings into Gemini empty.

### Gemini

Model: `gemini-3-flash-preview`. Prompt must request plain-text risk headline, top risks with KEY/title/assignee/days overdue, 24h actions, and counts — plus `{{input.pipedream.ret}}`.

### Email

Body = generated text only (`pipedream.ret.candidates[0].content.parts[0].text` → `props.body`). Subject e.g. `Overdue Jira risk digest`.

### Follow-up task (optional)

Only when user chooses create: one Jira create per run with projectId + issueTypeId set.

## Acceptance

Overdue seed issues produce a readable email (not JSON). Email-only path has no Create Issue node and does not request project/issue type IDs.
