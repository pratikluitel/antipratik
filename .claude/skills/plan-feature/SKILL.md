---
name: plan-feature
description: Plan the architecture for a larger feature in pratikluitel/antipratik and break it into GitHub tickets that implement-issue can pick up one at a time. Use when the user says "plan feature", "plan issue #N", "architect", "design the architecture for", or "break this into tickets", or when an issue asks to define an architecture or is too big for one PR. Accepts an issue number or a free-text feature description. For a single well-defined ticket, use implement-issue instead.
---

Plan the architecture for this feature in `pratikluitel/antipratik` and turn it into tickets:

**$ARGUMENTS**

This skill sits one level above `implement-issue`. It decides *what* gets built, *where* it lives and *in what order*. `implement-issue` later decides the line-level *how*, one ticket at a time.

### MAIN RULES
- DO NOT UNDER ANY CIRCUMSTANCE USE THE GITHUB MCP. Use only the `gh` CLI and local file reads.
- Never write application code, create branches or open PRs. The output is tickets.
- Create or edit nothing on GitHub until the user approves the plan in step 8.

## Workflow

### 1. Read the input

If the argument is an issue number, that issue becomes the **parent** issue:

```bash
gh issue view <N> --repo pratikluitel/antipratik \
  --json title,body,labels,comments \
  --jq '{title, body, labels: [.labels[].name], comments: [.comments[].body]}'
```

If it is free text, a new parent issue is created in step 9.

Either way, look for overlapping or prerequisite work:

```bash
gh issue list --repo pratikluitel/antipratik --state open --limit 100 --json number,title,labels
```

List every requirement and every open question. Each must be answered by the end of step 5.

### 2. Determine scope

Decide which of **BE**, **FE** and **Infra** the feature needs, based on the requirements. Treat labels as a hint only: features often reach further than their label.

### 3. Read the rules, then the code

Read the rules for every scope involved, in full:

| Scope | Read |
|---|---|
| BE | `app/antipratik-api/CLAUDE.md` |
| FE | `app/antipratik-ui/CLAUDE.md` and `app/antipratik-ui/AGENTS.md` |
| Infra | `infrastructure/CLAUDE.md` |

These files are the source of truth for the rules, which is why this skill does not repeat them.

Then find the closest existing feature and trace it through every layer the new one will touch:

- **BE:** `migrations/`, the component's `models.go` and `interface.go`, its `store/`, `logic/`, `api/` and `services/`, then `handlers/routes.go` and `main.go`
- **FE:** `src/lib/types.ts`, `src/lib/api.ts`, the page in `src/app/`, the components, and the matching admin form in `src/components/Admin/`

Base the design on what the code does today. If the code and a `CLAUDE.md` disagree on a fact (a path, an endpoint, a described behaviour), trust the code and list the mismatch in the plan. If the code breaks a *rule*, the rule still applies to new work.

Verify any existing behaviour the design depends on, such as cascading deletes, transactions or caching, instead of assuming it works. If it is broken, fixing it becomes its own ticket that blocks the ones relying on it.

### 4. Resolve open questions

Settle everything you can from the rules and existing patterns. Ask the user only about:
- product behaviour that the requirements leave open
- trade-offs that are expensive to reverse, such as the data model or a public URL

Ask these together, each with a recommendation. Never leave an open question for a ticket to answer.

### 5. Design the architecture

Cover only what applies:

- **Decisions:** each with its reason and the main alternative rejected
- **Backend:** owning component, `services/` interfaces added or changed, tables and migrations, what happens to existing data, auth and rate limiting
- **API contract:** method, path, auth, request and response shapes, validation limits, status codes. Be exact, including field names, types and which fields are optional or nullable. For updates, state what an omitted, `null` and empty value each do.
- **Frontend:** types, `api.ts` functions, components (new or reused), routes and URL params, context, new tokens, loading, empty and error states
- **Knock-on effects:** go through each of these and note only the ones affected
  - newsletter emails and their deep links (`components/broadcaster/`, `app/emails/`)
  - the admin panel
  - every place a changed type is rendered or a changed endpoint is called
  - deletes: what happens to rows and files that reference the deleted item
  - `app/antipratik-api/swagger/openapi.yaml`
  - nginx paths and upload limits, config, secrets
  - `CLAUDE.md` files that need updating
- **Out of scope:** what is deliberately left for later

Prefer the simplest design that meets the requirements. Do not build for hypothetical future needs, but say if a decision would block a follow-up the issue mentions.

### 6. Check the design against the rules

Go through every rule in each `CLAUDE.md` you read. Record the ones that shape this design and how it complies.

If the design breaks a rule, change the design. If the feature cannot be built without breaking one, stop and raise it with the user. Never bend a rule silently.

### 7. Split into tickets

- **One scope per ticket:** Backend, Frontend or Ops, never mixed. Work in `app/emails/` belongs to Backend.
- **One reviewable PR per ticket.** Split by capability, not by layer: a migration, store, logic and endpoint for one capability belong together.
- **`master` stays deployable after every merge.** It deploys to dev automatically. Make additive API changes first, move the frontend over, and remove old behaviour last.
- **Order by dependency,** normally Backend → Frontend. Point out tickets that can be done in parallel.
- **Repeat the API contract word for word** in the Backend ticket that builds it and each Frontend ticket that uses it.
- **Every requirement maps to a ticket,** or is listed as out of scope.

If everything fits in one ticket, say so. Suggest `/implement-issue` if the issue is already clear enough, otherwise draft that single ticket without a parent.

#### Ticket template

`implement-issue` reads only the ticket it is given, so each ticket must make sense without opening the parent.

- **Title:** `[Backend]`, `[Frontend]` or `[Ops]`, followed by an imperative title
- **Labels:** exactly one of `backend`, `frontend` or `ci-cd`, plus `enhancement`. `implement-issue` picks its scope from this label, so never add a second scope label.

```markdown
**Parent:** #<parent> · **Blocked by:** #<N> (or "nothing")

## Summary
<1–2 sentences: what this delivers and why>

## Requirements
<numbered; name the component, layer, interface or file each one belongs to>

## API contract
<exact shapes from step 5; omit if the ticket neither builds nor uses an endpoint>

## Architecture constraints
<decisions from the parent that this ticket must follow, and the rules that matter most here,
cited by file and number, e.g. "antipratik-api/CLAUDE.md Rule 15: ...">

## Acceptance criteria
<testable checkboxes, including edge cases and the Code Quality commands from that scope's CLAUDE.md>

## Out of scope
<what neighbouring tickets cover>
```

Include exact names and shapes where another ticket depends on them. Leave out function bodies and step-by-step edits.

#### Parent template

```markdown
## Architecture

### Summary
### Decisions
### Data model
### API contract
### Frontend design
### Rule compliance
### Tickets
<checklist in build order>
### Out of scope
```

Omit sections that do not apply.

### 8. Get approval (use Plan mode)

Enter plan mode if not already in it. The plan contains, in this order:

1. The architecture, using the parent template
2. A ticket table: order, title, label, blocked by
3. The full draft of every ticket
4. Any `CLAUDE.md` mismatches found in step 3
5. What will change on GitHub: the parent issue created or edited, and how many tickets created

Before presenting it, reread each ticket as if you had seen nothing else. Check that it has one scope, that its contract matches the other tickets, and that it leaves no question open.

Exit plan mode for approval. If the user asks for changes, update the affected tickets *and* the architecture so they stay consistent.

### 9. Create the tickets

Write each body to a file in the session's scratch directory and use `--body-file`, which avoids shell quoting problems. Work in this order:

**a. Parent**

New parent, labelled with every scope it covers:
```bash
gh issue create --repo pratikluitel/antipratik \
  --title "<title>" --label enhancement --label <scope> --body-file <parent.md>
```

Existing parent: fetch the body again in case it has changed, keep the original text unaltered, and append the architecture below it. If an `## Architecture` section from an earlier run exists, replace only that section.
```bash
gh issue view <parent> --repo pratikluitel/antipratik --json body --jq .body > <parent.md>
# append the architecture to the file, then:
gh issue edit <parent> --repo pratikluitel/antipratik --body-file <parent.md>
```

**b. Tickets**, one at a time in dependency order. Fill in the real parent and "Blocked by" numbers before creating each one:
```bash
gh issue create --repo pratikluitel/antipratik \
  --title "[Backend] <title>" --label backend --label enhancement --body-file <ticket.md>
```

**c. Checklist.** Fill in the parent's `### Tickets` section with the real numbers, then edit the parent again:
```markdown
- [ ] #<N> [Backend] <title>
- [ ] #<N> [Frontend] <title> (blocked by #<N>)
```

If a command fails, stop and tell the user what was and wasn't created. Before retrying, list the open issues again so nothing is created twice.

### 10. Report

Return the parent URL, the tickets in build order with their URLs, and the first command to run: `/implement-issue <N>`.
