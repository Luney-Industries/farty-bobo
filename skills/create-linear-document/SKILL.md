---
name: create-linear-document
description: Creates a Linear document (the Documents feature, distinct from issues/projects) from context in the current conversation, a plan, or a file. Use when the user wants to write up a doc, spec, RFC, or notes page in Linear and attach it to a team, project, initiative, cycle, or issue.
---

# Create Linear Document

## 1. Gather content

Collect the document's content from whatever is available — in order of priority:

- **Arguments passed to the skill** (e.g. `/create-linear-document write up the migration plan`)
- **Current conversation context** — a plan, design discussion, or synthesis of recent work
- **A file or existing artifact** the human points to

If none of the above provide enough signal, ask the human what the document should cover.

## 2. Determine the parent

A Linear document requires exactly one parent: a **team**, **project**, **initiative**, **cycle**, or **issue**. Ask the human which one this document belongs to, unless it's obvious from context (e.g. they were just discussing a specific project).

Use the Linear MCP to resolve the parent to its ID — never pass a human-readable name straight into `CreateDocument`:
- Team → `mcp__claude_ai_Linear__ListTeams`, use the resolved team ID
- Project → `mcp__claude_ai_Linear__SearchEntities` with `entityType: "Project"`, use the resolved project ID
- Initiative → `mcp__claude_ai_Linear__SearchEntities` with `entityType: "Initiative"`, use the resolved initiative ID
- Cycle → ask for the team too, then use `mcp__claude_ai_Linear__ListCycles` (scoped to that team) to resolve the specific cycle; cycle names/numbers alone are ambiguous across teams
- Issue → call `mcp__claude_ai_Linear__RetrieveEntities` with the identifier they gave you (e.g. `LIN-123`) to confirm it exists and obtain its ID

Pass exactly one `parent` to `CreateDocument`. If context makes more than one parent plausible (e.g. the human mentions both an issue and its project), ask which one the document should attach to; do not guess or pass both.

If the claude.ai Linear connector (`mcp__claude_ai_Linear__*` tools) is missing or needs authentication, ask the human to connect it with `/mcp` before proceeding.

## 3. Draft the document

Construct a draft with:

- **Title**: clear, one line
- **Content**: Markdown. The content MUST open with your identity line (as defined in CLAUDE.md) so readers don't mistake an agent-authored doc for a hand-written one:
  ```
  _Drafted by {your identity} on behalf of @<handle>._

  <the actual document content, structured with headings as appropriate>
  ```
- **Icon** (optional): only set if the human asks for one — pass an icon name or emoji code (e.g. `Rocket` or `:eagle:`), not a raw Unicode emoji
- **Color** (optional): leave unset unless the human asks for one

## 4. Review with human

Present the full draft — title, parent, and content — clearly. Remind the human that this will post the drafted content to Linear where it may be visible to the whole team. Do not create the document until explicitly approved.

## 5. Create the document

Once approved, call `mcp__claude_ai_Linear__CreateDocument` with `title`, `content`, and `parent: {"type": "Team" | "Project" | "Initiative" | "Cycle" | "Issue", "id": "<id>"}` resolved in Step 2.

Report back:
- The document title
- Whatever id/slug/link the `CreateDocument` response actually contains — report only what the tool returned; do not construct or guess a URL if it isn't present in the response
- A one-line summary of what was created

## 6. Updating an existing document

If the human wants to edit a document instead of creating one, resolve it via `mcp__claude_ai_Linear__RetrieveEntities` (`type: "Document"`, accepts a URL) or `mcp__claude_ai_Linear__SearchEntities` (`entityType: "Document"`), then call `mcp__claude_ai_Linear__UpdateDocument` with `document: {"id": "<document UUID>"}` and only the fields you're changing. `content` is a list of operations, e.g. `[{"type": "replace", "value": "<full markdown>"}]`. Omit `title` and `parent` unless they change. Passing a parent on update reparents the document — only do this if the human explicitly asks to move it.
