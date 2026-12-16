# Infrabello

Infrabello is the CRM built by a working roofing contractor. This plugin connects Grok Bot or Cursor to Infrabello's MCP server.

- Server: https://mcp.infrabello.com/mcp
- Sign-in: each person signs in with their own Infrabello login (OAuth with PKCE). The connector only shows that person's own company, and only what their role allows.
- Tools (16): whoami, list_jobs, get_job, list_customers, get_customer, list_proposals, get_proposal, get_schedule, get_open_times, list_options (all read-only); add_job_note, create_task, add_lead, add_appointment, add_job_tag (adds a tag the company already uses; never removes one); and move_job_stage (moves a job to another stage).
- Skills (3): morning-briefing, catch-me-up-on-a-job, follow-up-on-stale-leads (in `skills/`).
- It never deletes, and has no access to billing, payments, invoices, pricing, supplier orders or settings. Grok never messages customers itself and fires no instant automations, but the company's own timed rules (time in stage, inactivity) still run as usual and can contact customers.
- No variables or secrets are needed.

Support: support@infrabello.com. Publisher: DayTay Inc.
