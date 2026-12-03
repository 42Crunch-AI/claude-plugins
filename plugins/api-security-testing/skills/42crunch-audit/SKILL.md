---
name: 42crunch-audit
description: >
  Run a 42Crunch API Security Audit and fix SQG-blocking issues in an OpenAPI
  Specification file or GraphQL schema. Use this skill whenever the user wants
  to audit an OAS file or GraphQL schema for security issues, fix SQG-blocking
  issues, score an API, or remediate audit findings. Triggers on phrases like
  "run audit", "audit only", "fix audit issues", "SQG audit", "42crunch audit",
  "audit score", "audit my graphql schema", "graphql audit", or any request
  focused on static API-definition analysis and remediation without running a
  live scan.
  If the tools of the 42Crunch MCP server (audit_report, scan_run, guide) are
  also available, this skill's first section decides which to use: the server
  for Platform credentials, this skill for token plans.
---

# 42Crunch Audit Skill

Runs a single phase: **Audit** (static analysis of an OpenAPI definition or
GraphQL schema, SQG reporting, and SQG-blocking fix loop). Requires explicit
user permission before execution. Does **not** run a live scan — use the
`42crunch-scan` skill for that.

---

## When the 42Crunch MCP server is connected

Check this before anything else, pre-flight included. If this session has the
tools of the 42Crunch MCP server (42c-ast-mcp): `audit_report`, `sqg_report`,
`scan_run`, `env_status` and `guide` (in Claude Code, named
`mcp__<server>__audit_report` and so on), first find out whether the server can
run. It works only with Platform credentials (Team 10, Team 25, Enterprise);
token plans (Starter, Individual, Individual Pro) need this plugin.

1. Call the server's `env_status` tool, without `check`. If its `tokenSource`
   is anything other than `missing`, the server has Platform credentials: hand
   over to it (below).
2. Otherwise, run only the credential check of Step 2 in
   `../../references/pre-flight.md`, which never reads the token:
   - `MODE=token` or `MODE=token_limit`: keep using this skill, from the Entry
     Point. Don't call the server's tools, and don't suggest disabling the
     plugin: a token plan needs it.
   - Any other mode: hand over to the server; its `env_status` says what is
     missing.

To hand over:

- Stop following this skill. Call the server's `guide` tool with topic
  `audit`, and follow what it returns.
- Never run `42c-ast` in a shell, never install or update it, and never read
  or ask for the API key: the server has its own credentials.
- Tell the user once: "The 42Crunch MCP server is connected, so I'm using it
  instead of the 42crunch-api-security-testing plugin. You can disable the
  plugin with `/plugin`."

---

## Entry Point

1. **Pre-flight checks.** Read `../../references/pre-flight.md` and complete
   all steps (setup, API definition resolution, tag detection). When prompting
   for file selection, use the context `"audit"` (e.g. "Which one should I
   audit?"). Pre-flight sets `API_TYPE` (`oas` or `graphql`) — carry it
   forward. Do not proceed if any step fails or the user cancels.

2. **Ask for permission.** Call `AskUserQuestion`:
   - **question**: `"Ready to run a 42Crunch Audit on <filename>. This will analyse your <OAS file / GraphQL schema> and produce a scored report. Shall I proceed?"`
   - **options**: `["Yes, proceed", "No, cancel"]`

3. **Execute the Audit.** Mode is already resolved from pre-flight — do not
   re-derive it. Read the workflow file for the resolved `API_TYPE` — and
   only that file:
   - `API_TYPE=oas` → `../../references/audit-workflow.md`
   - `API_TYPE=graphql` → `../../references/graphql-audit-workflow.md`

   Apply only the commands for the identified mode throughout.
   The workflow runs the audit, then presents a **developer-readable,
   risk-classified report** (OAS: SQG-Blocking / Security / Data Validation /
   Spec Conformance tiers; GraphQL: Resource Limiting / Data Validation
   tiers) with plain-English titles and risk descriptions — no raw rule IDs.
   It then pauses and asks the user to consent before applying any fixes.
   Fixes are only applied after explicit confirmation.

4. **Present the final audit summary** (see Output Format below).

5. **Recommend next steps** based on the outcome:

   **If SQG PASSED (`API_TYPE=oas`):**
   > "Your audit is complete and the SQG is passing. The natural next step is to
   > run a live scan to test conformance and authorization against a running
   > instance of your API. Just say `run scan` when your API server is available."

   **If SQG FAILED (user declined to fix):**
   > "Your audit findings are saved above. When you're ready to address the
   > SQG-blocking issues, run `42crunch-audit` again on this file and I'll apply
   > the fixes. Once the audit passes, run `42crunch-scan` to test the live API."

   **If no issues found (`API_TYPE=oas`):**
   > "No issues found — your API has a clean audit result. Run `42crunch-scan`
   > to verify the live API matches its contract."

   **`API_TYPE=graphql` (passed or clean):** replace the scan suggestion with:
   > "The natural next step is a live conformance scan against your running
   > GraphQL endpoint — say `run scan` when the server is available. If your
   > server's GraphQL engine doesn't yet enforce the constraint and cost
   > directives added here, wiring that up is worth scheduling too."

Only continue after explicit user confirmation at each permission prompt.

---

## Output Format

After the audit completes, produce a summary in this shape.

**`API_TYPE=graphql`** — GraphQL reports carry a single score: drop the
`(Security: … · Data Validation: …)` suffix from the `Score:` row and the
`Data:` segment from the `Score change:` row; label the file row
`Schema updated:` instead of `OAS updated:`. Everything else is identical.

```
Audit Complete
  Score:          <score> / 100  (Security: <sec-score> · Data Validation: <data-score>)
  Score change:   <initial-score> → <score>  (<delta>)  |  Data: <initial-data> → <data-score>  (<data-delta>)   ← omit if no fixes applied
  SQG:            PASSED  (<sqg-name> — your org's security quality gate is met)    ← platform mode, passed
  SQG:            FAILED  (<sqg-name> — the quality gate is not met; fixes above are required)    ← platform mode, failed
  SQG:            N/A  (Token mode — no automated gate; user-defined thresholds applied this session)    ← token mode
  Mode:           Platform / Token
  Tag:            <category>:<tagname>             ← platform mode only, when a tag is assigned; omit this row if no tag
  Issues fixed:   2 SQG-blocking  (0 security · 2 data validation)
  OAS updated:    <path/to/openapi.json>

```

Show only the one SQG line that matches the current mode and result.

The `Score change:` row is produced from the delta values computed in Step 4 of
`../../references/audit-workflow.md`. Omit it when no fixes were applied (user
declined at the consent gate, or there were no SQG-blocking issues).

If the user declined to apply fixes, note that instead.
