# Devnagri AI and memory on Yuxi

状态：implemented
类型：feature
Owner：backend/yuxi/modules/agents/presets/devnagri_workflow_designer.py

## 问题

The existing workflow canvas needs an AI planner with persistent conversation context. It also needs to retain ownership of its executable node catalog, graph validation, and workflow saving.

## 决策

### 实现方案

Run a Devnagri-branded Yuxi checkout beside the existing workflow application. Yuxi supplies the Gemini provider, dedicated workflow designer Agent, Agent Sessions API, persistent conversations, and its user memory middleware. The workflow designer's runtime excludes filesystem, plugin, cooperation, skill, and externally selected tools; only Yuxi's memory middleware can add tools. The workflow web server uses an APP-scoped `agents` key and a stable end-user identity derived from the signed-in tenant, workspace, and user. It submits a catalog-bound planning request, then reads the accepted Input and its completed Turn. Yuxi stores the session and final response; the web application verifies every proposed catalog ID and asks the workflow service to validate the generated graph before offering it to the user.

Local Compose disables knowledge services because this integration uses AI planning and memory. Yuxi's source and MIT license notice remain intact. The workflow application does not call Gemini directly.

## 替代方案

- Keep a direct Gemini request in the workflow web app: simpler to deploy, but duplicates model integration and lacks Yuxi's persistent conversation and memory behavior.
- Replace the workflow UI with Yuxi: removes the existing canvas and workflow runtime.

## 后果

The AI planner requires Yuxi's API, worker, PostgreSQL, Redis, sandbox runner, and a configured Gemini key. Its request receipt is asynchronous; a successful submission is not a completed draft. The workflow UI remains usable without Yuxi, while Create with AI reports a configuration or availability error. Yuxi memory follows its own user preference and explicit-write rules.

## 验证

- Live local HTTP request through an APP-scoped key created an Agent session, accepted a prompt, and returned a completed Turn selecting the exact supplied action ID.
- A second end-user identity received HTTP 404 when reading the first user's session; the first identity received HTTP 200.
- Provider and preset unit tests passed. The local `/api/system/info` response and frontend HTML served the Devnagri brand.
- The restricted planner tests reject filesystem, plugin, cooperation, skill, and external tool assembly.
- The web app's AI route has no direct Gemini request and checks each proposed ID against the workspace node catalog before graph validation.
