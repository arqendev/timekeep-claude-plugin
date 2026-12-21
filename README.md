# Timekeep for Claude

Timekeep is attendance, HR and payroll software for Philippine small businesses. This plugin connects Claude to your Timekeep business so you can check live attendance, review last cutoff's lates, absences and overtime, plan the next roster, see leave balances and pending requests, review labor costs, and prepare draft payroll runs for human review.

## What you can ask

- "Who is late, missing, or on leave today, and what requests are waiting on my decision?"
- "Analyze last cutoff's lates, absences, and overtime, then propose an optimized roster for next cutoff."
- "Run a pre-payroll readiness check on our latest draft regular payroll run."
- "How did our labor cost change over the last six months?"

## Setup

1. Install the plugin. In Claude Code, run:

   ```
   /plugin install timekeep --marketplace arqendev/timekeep-claude-plugin
   ```

   On Claude Code older than 2.1.275, run `/plugin marketplace add arqendev/timekeep-claude-plugin`, then `/plugin install timekeep@timekeep`.

   Claude connects to the Timekeep MCP server at `https://app.timekeep.ph/mcp`.
2. Sign in to Timekeep when Claude asks, and choose the business to connect.
3. The business owner controls access in **Settings > AI access**: **Off**, **Read only**, or **Read and write**. AI access is off by default.

Each connection is pinned to one business and keeps the signed-in user's role and branch or department reach.

## What the plugin contains

- `.claude-plugin/marketplace.json`: lists this plugin so Claude Code can install it straight from this repository.
- `.mcp.json`: points Claude at the Timekeep MCP server over HTTPS. Sign-in uses OAuth 2.1 with PKCE; no passwords or API keys are stored in the plugin.
- `skills/get-started/SKILL.md`: teaches Claude the core Timekeep workflows and safety rules.

The plugin runs no local code, installs no packages, and has no hooks. Its only network traffic is to `app.timekeep.ph`, the Timekeep service you sign in to.

## Data and safety

- Claude asks for your confirmation before any write, such as saving a schedule, correcting a timesheet, deciding a request, or starting a draft payroll run.
- Raw TIN, SSS, PhilHealth, Pag-IBIG, and bank account numbers are never returned.
- Final payroll approval, employee separations, role changes, and billing always stay inside Timekeep.

Privacy policy: https://v2.timekeep.ph/legal/privacy
Terms of service: https://v2.timekeep.ph/legal/terms
Support: https://v2.timekeep.ph/contact
