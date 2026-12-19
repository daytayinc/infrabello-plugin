# Infrabello

Infrabello is the CRM built by a working roofing contractor. This plugin connects Grok Bot or Cursor to Infrabello's MCP server.

- Server: https://mcp.infrabello.com/mcp
- Sign-in: each person signs in with their own Infrabello login (OAuth with PKCE). The connector only shows that person's own company, and only what their role allows.
- Tools (19): whoami, list_jobs, get_job, list_customers, get_customer, list_proposals, get_proposal, get_schedule, get_open_times, list_options, list_proposal_templates, get_job_measurements (reads a job's roof measurement reports and blueprint takeoffs); the tools up to here are all read-only; add_job_note, create_task, add_lead, add_appointment, add_job_tag (adds a tag the company already uses; never removes one); move_job_stage (moves a job to another stage); and create_proposal_draft (starts a DRAFT estimate on a job from the template, or a blank estimate, and the roof measurement report, or none, that the person chooses; only for a role that can see prices; never sent).
- Skills (4): morning-briefing, catch-me-up-on-a-job, follow-up-on-stale-leads, draft-an-estimate (in `skills/`).
- It never deletes, never sends an estimate, and has no access to billing, payments, invoices, job costing, supplier orders, the price catalog or settings. A draft estimate is priced from the company's own template, only a role that can see prices can start one, and only a person sends it, from Infrabello. Grok never messages customers itself and fires no instant automations, but the company's own timed rules (time in stage, inactivity) still run as usual and can contact customers.
- No variables or secrets are needed.

Support: support@infrabello.com. Publisher: DayTay Inc.
