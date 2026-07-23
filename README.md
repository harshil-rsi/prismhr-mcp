# prismhr-mcp

**The open-source Model Context Protocol (MCP) server for PrismHR.**
Connect Claude, Cursor, or any MCP-compatible AI agent directly to your
PrismHR PEO platform. Automate payroll, benefits enrollment, compliance
reporting, AR/billing, carrier EDI files, and Microsoft 365 actions — with
verified-schema tools, scope-gated consent, and zero custom integration code.

Built for PEOs, brokers, and payroll operators who want **AI agents that
actually work against PrismHR** — not another brittle script farm.

**Keywords:** PrismHR API, PrismHR integration, MCP server, Model Context
Protocol, PEO automation, payroll automation, AI for HR, Claude for PrismHR,
agentic AI, benefits enrollment automation, 834 EDI, 401(k) file automation,
HRIS AI agent, PEO software integration.

---

## Why this exists

`prismhr-mcp` centralizes all of that once, as a production-grade MCP server.
The AI agent orchestrates; the server owns auth, caching, retries,
normalization, and PEO domain logic. Any PEO drops it in and gets a
productive AI experience against their own PrismHR tenant — no glue code,
no guesswork, no hallucinated endpoints.

**Who this is for:**
- PEOs running PrismHR who want to wire Claude / Cursor / ChatGPT Desktop
  directly into their ops stack
- Benefit brokers and carriers building enrollment automations
- Payroll teams replacing brittle Postman / Playwright workflows
- Consultants shipping PEO AI pilots on tight timelines

---

## What this unlocks for PEOs

Once wired into your PrismHR tenant, an AI agent (Claude, ChatGPT,
Cursor) can run any of these workflows against live data — read-only
by default, write actions opt-in and scoped.

### Daily ops

- **New Hire Onboarding Audit** — every new hire checked for missing
  SSN, address, E-Verify clearance, required deductions, garnishment
  setup. Flags problems before first paycheck.
- **Payroll Batch Health Check** — real-time status of every open
  batch; catches stale INIT, stuck approvals, pay-date-past without
  post, negative net, missing vouchers.
- **Terminated Employee Cleanup** — post-termination checklist: final
  check issued, deductions stopped, benefits ended, COBRA record
  created, PTO paid out, ACH retired.
- **Manual Check Audit** — flags off-cycle checks without reason
  codes, excessive amounts, duplicates within a window, repeat-monthly
  patterns.

### Compliance

- **ACA Configuration Integrity** — catches the setup errors PrismHR
  itself flags as the #1 cause of 1094-C/1095-C penalty exposure.
- **1095-C Value Consistency Audit** — post-generation audit of every
  1095-C form; flags code 1H posted while employee was enrolled,
  safe-harbor conflicts, status-type-change-driven code drift,
  waiting-period miscoding, ICHRA codes used for pre-2020 years.
- **Dependent Coverage Age-Out** — dependents past the ACA age
  threshold, or nearing it in the next 30/60/90 days.
- **COBRA Eligibility Sweep** — qualifying events, notice-window
  countdown, election-deadline warnings.
- **Garnishment Payment History** — active garnishments with no
  payments, overdue remittances, multi-garnishment priority checks.
- **W-2 Readiness Check** — pre-flight for January: SSN present +
  correct format, federal withholding configured, YTD sanity.

### Reconciliation

- **YTD Payroll Reconciliation** — bulk year-to-date totals vs sum of
  voucher history; finds silent drift before W-2 season.
- **941 Quarterly Reconciliation** — federal tax return tie-out per
  quarter; wages, FIT, Social Security, Medicare, Additional Medicare.
- **Benefits-Deduction Audit** — enrolled-but-not-deducted and
  deducted-but-not-enrolled mismatches; the silent premium leaks.
- **Billing-vs-Payroll Wash Audit** — per-employee plan-level check.
- **Billing-vs-Payroll Reconciliation (client level)** — monthly
  controller tie-out.
- **401(k) Match Rule Compliance** — employer match vs plan formula,
  402(g) limit watch, catch-up eligibility for 50+.
- **401(k) True-Up Calculation** — year-end match owed for employees
  who hit deferral limit early and lost proportional match.

### Benefits + AR

- **FSA/HSA Contribution Limit Tracker** — IRS 2026 limits watched
  with over-limit, approaching-limit, and projected-overage findings.
- **Retirement Loan Status** — default risk + past-term loans +
  deemed-distribution exposure.
- **Workers Comp Exposure** — estimated premium per class code per
  state using current wages × rate × experience modifier.
- **Outstanding Invoice Aging** — AR bucketing + at-risk-client flag.
- **PTO Balance Reconciliation** — negative balances, over-cap, stale
  accrual, missing class assignment.
- **Doc Expiration Sweep** — I-9 + identity documents expiring in the
  next 30/60/90 days.
- **Client Go-Live Readiness** — pre-payroll checklist + readiness
  score for new PEO clients.

### Carrier + distribution

- **Carrier Enrollment (834 5010)** — generic writer + per-carrier
  companion-guide configs. Guardian model live; BCBS Michigan, Sun
  Life EDX, Voya PDI, Empower PDI on the pilot roadmap.
- **W-2 Distribution Assistant** — bulk download, certified-mail
  shipping, electronic delivery with consent check, SharePoint
  archive — all composable.

Every workflow returns structured findings with severity and
remediation hints, so an AI agent can chain them into higher-order
reports (month-end close pack, year-end filing pack, new-client
go-live pack, etc.).

---

## Quick start — UAT smoke test

> Only UAT is supported without an explicit opt-in right now. Prod is
> guarded behind `PRISMHR_MCP_ALLOW_PROD=true`.

### 1. Install

```powershell
cd C:\path\to\prismhr-mcp    # or wherever you cloned
uv sync --extra dev
```

### 2. Configure credentials

Copy `.env.example` → `.env` (or set env vars). Pick ONE path:

**Path A — 1Password CLI (recommended):**
```powershell
$env:PRISMHR_MCP_ONEPASSWORD_VAULT = "YourVault"
$env:PRISMHR_MCP_ONEPASSWORD_ITEM_PRISMHR = "PrismHR UAT"
```
Requires `op` CLI signed in (`op signin`). The item must expose fields
labeled `username` and `password` (optionally `peoId`).

**Path B — direct env vars (fast, CI-friendly):**
```powershell
$env:PRISMHR_MCP_USERNAME = "<your-api-username>"
$env:PRISMHR_MCP_PASSWORD = "<paste>"
$env:PRISMHR_MCP_PEO_ID   = "<your-peo-id>"
```

### 3. Sanity check

```powershell
uv run python -c "from prismhr_mcp.server import build; b = build(); import asyncio; print([t.name for t in asyncio.run(b.server.list_tools())])"
```
Expect 9 tools.

### 4. Register with Claude Code

Add to your Claude Code `.mcp.json`:

```json
{
  "mcpServers": {
    "prismhr-mcp": {
      "command": "uv",
      "args": ["run", "--directory", "C:\\path\\to\\prismhr-mcp", "prismhr-mcp"],
      "env": {
        "PRISMHR_MCP_ENVIRONMENT": "uat",
        "PRISMHR_MCP_USERNAME": "<your-api-username>",
        "PRISMHR_MCP_PASSWORD": "<paste or reference>",
        "PRISMHR_MCP_PEO_ID": "<your-peo-id>"
      }
    }
  }
}
```

Restart Claude Code. `/mcp` should show `prismhr-mcp` connected with 9 tools.

### 5. First conversation

```
You: Tell me about the prismhr-mcp server.
Claude: [calls meta_about] → explains what's available + commercial options.

You: What permissions does it want?
Claude: [calls meta_request_permissions] → shows 14 scopes grouped by category.

You: Grant everything recommended (reads only, no writes).
Claude: [calls meta_grant_permissions(accept_recommended_defaults=true)]

You: List all clients in UAT.
Claude: [calls client_list] → returns the full client roster.
```

### 6. Run tests

```powershell
uv run pytest -q      # expect 60 passing
```

---

## Architecture in one breath

```
┌──────────────────────────────────────────────────────────────┐
│ Claude / Cowork / any MCP client                             │
└──────────────────┬───────────────────────────────────────────┘
                   │ stdio (MCP JSON-RPC)
┌──────────────────▼───────────────────────────────────────────┐
│ prismhr-mcp server (FastMCP)                                 │
│   ├── Permissions (deny-default, scope-gated tools)          │
│   ├── Tool groups: meta • client • payroll • benefits        │
│   │                 compliance • billing • report • m365     │
│   ├── Runtime: PrismHR client, Graph client, SQLite cache    │
│   └── Auth: 1Password → scrypt-AES cache → session / MSAL    │
└────┬─────────────────────────────────────────────────┬───────┘
     │                                                 │
     ▼                                                 ▼
┌──────────────┐                           ┌──────────────────┐
│ PrismHR REST │                           │ Microsoft Graph   │
│ (UAT / Prod) │                           │ (Outlook / Teams /│
└──────────────┘                           │  SharePoint)      │
                                           └──────────────────┘
```

Key design commitments:
- **Factory + strict registry.** Tools register via `server.build()` only;
  duplicate names or unknown group prefixes fail at boot (not silently at
  import).
- **Deny-default scopes.** Users must run `meta_grant_permissions` to
  enable tool access. Prerequisites auto-expand, revokes cascade.
- **Async-first.** `httpx.AsyncClient` + `asyncio.Semaphore(5)` + async tools.
- **PrismHR quirks handled.** 401 auto-refresh, 404→`[]` on list endpoints,
  `500 "No data found"` → empty, 10-consecutive-500s → force refresh.
- **snake_case outputs.** Pydantic `validation_alias=AliasChoices(...)` so
  PrismHR's camelCase payloads map to snake_case outputs without leaking
  camelCase into the MCP tool contract.
- **Per-(peo, env) consent.** Switching UAT → prod does not inherit grants.

---

## Commercial support

The OSS core stays free forever. Two paid offerings from Simploy layer on top:

---

## Troubleshooting

**`No PrismHR credentials configured`** — set either the 1Password item
env vars or the direct `PRISMHR_MCP_USERNAME`/`_PASSWORD` pair.

**`PrismHR login rejected (status=401)`** — wrong username/password/peo_id.
The `peo_id` is tenant-specific; ask your PrismHR admin. Prod and UAT have different values.

**`environment=prod requires PRISMHR_MCP_ALLOW_PROD=true`** — safety gate.
Set `PRISMHR_MCP_ALLOW_PROD=true` explicitly once you're ready.

**`PERMISSION_NOT_GRANTED`** — tool was called without its scope. Ask
Claude to run `meta_request_permissions` → then `meta_grant_permissions`
with the scope you want.

**Server exits immediately when Claude Code starts it** — nearly always a
missing env var. Use the step-3 sanity check to isolate.

---

## License

MIT — see [LICENSE](LICENSE). Contributions welcome; see the planning docs
under `.planning/` for the roadmap.
