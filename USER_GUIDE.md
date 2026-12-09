# Spec Bridge for Jira Cloud — User & Admin Guide

Welcome to **Spec Bridge**! This guide walks Product Managers, Engineers, and Jira Administrators from your first minute after installation to multi-level hierarchy decomposition, drift protection, and AI coding-agent handoffs.

- **Marketplace Listing:** https://marketplace.atlassian.com/apps/562168567
- **Interactive Browser Sandbox & 90s Video:** https://orphik.github.io/spec-bridge-community/
- **24h-SLA Customer Support Desk:** https://orphik.atlassian.net/helpcenter/SUP/contact-us

---

## 1. Your First 60 Seconds After Clicking "Try It Free"

### Step 1 — Reveal the Spec Bridge Panel on Any Jira Work Item
In Jira Cloud's modern issue view, newly installed apps sit collapsed under the **Apps** button until you open them once:

1. Open any Jira **Epic** or **Story** in your project.
2. Right beneath the issue title/summary, click the **Apps** icon (puzzle-piece / `+` action bar) and select **`Spec Bridge — AI Spec Pre-Flight`**.
3. The Spec Bridge panel opens directly below the Description field (and works in both full-page issue views and narrow `500px` Kanban/Backlog side-drawers, in Light or Dark mode).

### Step 2 — Choose Your Role View & AI Execution Mode (Top Right of Panel)
- **Role Perspective (`Unified | PM View | Engineer View`):**
  - **`PM View`** focuses on user outcomes, business impact, and scope boundaries without database/framework jargon.
  - **`Engineer View`** exposes system invariants, brownfield repo touchpoints, `Flag Gap`, and raw `Spec Kit` / `OpenSpec` / `JSON` projections.
  - **`Unified`** shows both side by side for live refinement sessions.
- **AI Credit Pill (`AI: X / Y cr left (~N runs)`):** Shows your remaining included monthly live AI runs at a glance. You can also toggle **`$0 Sandbox`** anytime to simulate the full workflow at **0 credit cost** during team training.

---

## 2. Optional 2-Minute Project Setup (`Spec Bridge Constitution`)

Every Jira project has a standing architectural and product ruleset inherited automatically by every specification compiled in that project.

1. In your Jira project's left sidebar, open **Project Settings → Apps → Spec Bridge Constitution**.
2. **Pick a 1-Click Stack or Compliance Preset** (or customize your own lines):
   - *TypeScript / Next.js* · *Python / FastAPI* · *Java / Spring Boot* · *C# / .NET* · *SOC2 / HIPAA Strict* · *Product-Only (Stack-Agnostic)*
3. **Check Your Custom Acceptance Criteria Field Names:**
   - By default, Spec Bridge looks for `Acceptance Criteria, AC, Conditions of Satisfaction`. If your Jira screen uses a custom field name (for example, `Testable AC` or `Definition of Done`), add its exact label to the comma-separated list so Spec Bridge populates it automatically.
4. Click **Save Constitution & Quota**.

---

## 3. Daily Workflows

### Workflow A — Turn a Confluence PRD or Blank Epic into Child Stories
Use this on any **container work item** (`Epic`, or enterprise `Portfolio Epic`, `Capability`, or `Feature`):

1. **Link Your PRD (or Write a Short Epic Summary):**
   - If you already linked a Confluence page to the Jira Epic, Spec Bridge auto-detects it as a 1-click pill. Otherwise, paste any Confluence page URL, `/wiki/x/...` share link, or numeric Page ID into the input box (or simply type 1–3 sentences in the Epic Summary/Description if you don't use Confluence).
2. **Click `1. Scan PRD`:**
   - Spec Bridge scores initial clarity (`Spec Readiness Coach`) and deals 2–5 **Pre-Flight Decision Cards** catching unstated auth rules, edge cases, contradictions, and Phase 2 scope creep.
3. **Resolve or Park Each Card:**
   - Click a recommended option, enter a custom rule (`Lock Custom Rule`), click **`Accept All Recommended`**, or click **`Send to Parking Lot`** to quarantine Phase 2 ideas into an explicit **Out-of-Scope (Non-Goals)** list.
4. **Click `2. Compile Child Stories` (or `Capabilities` / `Features`):**
   - Spec Bridge creates vertically sliced child work items in Jira, populates each child's **Two-Zone Description** + custom **Acceptance Criteria** field, **and** writes an executive Two-Zone summary (Scope, Locked Guardrails, and Non-Goals) onto the **parent Epic's Description**.

---

### Workflow B — Harden a Rough 2-Sentence Jira Story or Slack Thread in Place
Use this on any **leaf work item** (`Story`, `User Story`, `Task`, `Bug`, or `Sub-task`) when there is no PRD:

1. Paste raw notes, bullet points, or a `#product-eng` Slack thread into the Story's `Description` (or even just write a clear 1-sentence Summary).
2. Open Spec Bridge and click **`1. Harden Jira Item`**.
3. Resolve the edge-case Decision Cards (any locked guardrails from parent Epics/Features are inherited automatically in the **Parent Alignment** bar).
4. Click **`2. Lock Item Spec`**. Spec Bridge writes the structured **EARS Requirements**, **Gherkin (`GIVEN / WHEN / THEN`) Scenarios**, and **Explicit Non-Goals** into the top zone of your Jira `Description`, preserves your original Slack/human notes untouched below `--- SPEC BRIDGE DIVIDER ---`, and cascades Gherkin ACs into your custom `Acceptance Criteria` field.

---

### Workflow C — Catch Mid-Sprint PRD Drift & Block Stale Tickets
When someone edits a linked Confluence PRD on Tuesday afternoon after stories were already locked on Friday:

1. Open the Epic in Jira and click **`Check PRD Drift`**.
2. If the Confluence page's SHA-256 content changed, Spec Bridge marks affected specs **`DRIFTED`** and deals targeted **Delta Decision Cards** for only what changed.
3. Resolve the Delta Card and click **`2. Re-Compile Child Stories`** to lock `v2` (updating existing child stories in place rather than creating duplicates).
4. Click **`Diff v1→v2`** on any child row to review an inline red/green structural diff of added/changed requirements, scenarios, and non-goals.

#### Enabling Optional Jira Workflow Gatekeepers & JQL Search (For Jira Admins)
To prevent developers or agents from moving drifted tickets into *In Progress*:
1. Go to **Project Settings → Workflows** and edit your workflow.
2. Select the **`In Progress`** transition → **Validators** → **Add Validator**.
3. Choose either native Spec Bridge validator:
   - **`Spec Bridge: Block Drifted Specs`** *(Recommended)* — Allows normal tickets; blocks any issue whose spec is currently `DRIFTED` until reviewed.
   - **`Spec Bridge: Require Locked AI Spec`** *(Strict mode)* — Requires `specBridgeStatus = "LOCKED"` before work begins.
4. Publish the workflow. You can also filter across Jira using native JQL aliases:
   - `specBridgeStatus = "LOCKED"`
   - `specBridgeStatus = "DRIFTED"`
   - `specBridgeVersion >= 2`

---

### Workflow D — Hand Off Locked Specs to AI Coding Agents (0-Credit Exports & MCP)

Once a work item shows **`v1 LOCKED`**:

1. **Zero-Token Dialect Exports:** Switch to **`Engineer View`** (or `Unified`) and click **`speckit`** (GitHub Spec Kit), **`openspec`** (OpenSpec), **`markdown`**, or **`json`** on any spec row, then click **`Copy Spec Bundle`**. Exporting cached specs costs **0 credits and 0 tokens**.
2. **1-Click Coding Prompt (`Copy Agent Prompt`):** Copies a strict implementation prompt for **Cursor**, **Claude Code**, **GitHub Copilot**, **Antigravity**, or **Rovo Dev** instructing the agent to honor all Parent Guardrails, obey Explicit Non-Goals, and flag undocumented codebase gaps instead of guessing.
3. **Drop Starter Rules into Your Repo:** Copy the matching rule file from [`./starter-kit`](./starter-kit) (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules/spec-bridge.mdc`, or `.github/copilot-instructions.md`) into your git repository root.
4. **Brownfield Repo Map & Bidirectional `Flag Gap`:**
   - Click **`+ Attach Repo Map`** in `Engineer View` to attach existing file paths/modules (zero source code uploaded) before compiling so stories reference your real files.
   - If an engineer or coding agent discovers an undocumented API or schema limit mid-sprint, click **`⚠ Flag Gap`** (or invoke the `flag-implementation-gap` Rovo/MCP action) to mark the story `DRIFTED` and deal a `[Drift / Agent Gap]` Decision Card back to the PM.

---

## 4. How Two-Zone Protection & Monthly AI Credits Work

### Two-Zone Description Protection (Zero Overwritten Human Notes)
- **Top Zone (Spec Bridge Managed):** Protected by a cryptographic `Spec Block Hash`. If a teammate manually edits text inside the top spec zone in Jira, Spec Bridge **halts auto-overwrite** and displays a yellow **`Two-Zone Protection Triggered`** banner so human edits are never silently wiped.
- **Bottom Zone (Below `--- SPEC BRIDGE DIVIDER ---`):** Anything written under `### Engineering Notes` (PR links, spike notes, Slack context) is **100% preserved** across every `v1 → v2 → v3` re-sync.

### Predictable AI Credits & Zero Customer Rovo Credit Burn
- **0 Customer Rovo Credits Burned in the Issue Panel:** PRD scans, Decision Cards, compilations, and drift checks in the Spec Bridge Issue Panel run inside Spec Bridge's flat Marketplace subscription (`$10/mo` up to 10 users) and **never draw from your organization's shared Atlassian Rovo credit pool**.
- **Automatic Seat-Tier Scaling & Reset:** Included monthly credits scale automatically with your Jira team size (`15 → 40 → 100 → 250 cr/mo` on Standard; `4x` higher on Advanced Edition) and reset on the **1st of every month (UTC)**.
- **0-Credit Operations:** Viewing locked specs, `Diff v1→v2`, `Spec Kit` / `OpenSpec` / `JSON` exports, unchanged PRD re-scans (SHA-256 cached), single-issue MCP reads, and **`$0 Sandbox Mode`** always consume **0 credits**.

---

## 5. Quick Troubleshooting FAQ

- **"I installed Spec Bridge, opened a ticket, and don't see the panel yet."**
  Click the **Apps** button right beneath the Jira issue title and click **`Spec Bridge — AI Spec Pre-Flight`** once. Jira remembers your panel state after the first click.
- **"Child story creation returned a `400` required-field error."**
  Some enterprise Jira projects configure mandatory custom fields on the `Create Issue` screen (such as *Component* or *Team*) with no default value. Either set a default value for that field in Jira Project Settings, or create the empty Story stub manually and run **Workflow B (`Harden Jira Item`)** directly on it.
- **"Spec Bridge couldn't read my Confluence PRD URL."**
  Verify the page lives on the **same Atlassian Cloud site** as your Jira project and that your Jira user has permission to view that Confluence space. For external docs (Google Docs / Notion), paste the text into the Epic's `Description` below the divider and click **`1. Scan PRD`**.
- **Need fast help or a custom workflow tweak?**
  Open **`Support & Feature Feedback`** at the bottom right of the Spec Bridge panel, click **`Copy Diagnostic Snapshot (Zero PII)`**, and paste it into our [**24h-SLA Support Portal**](https://orphik.atlassian.net/helpcenter/SUP/contact-us) or [**GitHub Discussions**](https://github.com/orphik/spec-bridge-community/discussions).
