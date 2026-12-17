# uservox-mcp

Claude Code plugin that connects your AI client to the Uservox MCP server — leads, call
transcripts, analytics, agents and WhatsApp. Remote MCP over OAuth 2.1 with PKCE; no API key.

## Install

```
/plugin marketplace add girnarai/uservox-mcp
/plugin install uservox-mcp@uservox
```

(Override with `--scope user` to install for every project instead of just the current one.)

Then run `/mcp` and approve the consent screen in the browser tab that opens.
The plugin adds one remote server, `uservox`, at `https://mcp.uservox.ai/mcp`.

## What the tools can do — in plain words

Every tool below is an explicit call made by the signed-in user's own AI client. Nothing runs on a
schedule and nothing acts on its own. A read-only grant sees only read tools (89) and none of the writes.

  Read        leads, call records, transcripts and summaries, agents, processes, FAQ sets, SOPs,
              WhatsApp templates / conversations / settings / contacts, phone lists, analytics,
              decisions, attempts, call quality; billing and admin reads on the grants that allow them.

  Write       the note on a lead (lead_update); agent prompts and metadata; process metadata (not its
              do-not-call or calling-window settings); FAQ sets; SOPs; WhatsApp settings, routes and
              templates; do-not-call (blacklist) entries; page configs.

  Send        anything that leaves the server, always one at a time:
                invoices_send_email           emails one invoice to a recipient
                leads_export_async             asks Uservox to email an export to the account holder
                whatsapp_templates_send_test   ONE test WhatsApp message; refused if the contact
                                               has opted out of these messages
                whatsapp_templates_sync        submits a template to Meta for approval

  Delete      faq_sets_delete, whatsapp_templates_delete, decisions_archive (archive),
              leads_bulk_execute op=delete (leads by leadId, dry run by default),
              phoneLists_remove (whitelist entries only), and the link tools
              (agent_detach_sections, agent_unlink_parent, process_unlink_parent,
              slot_graph_detach_agent).

  Access      users_invite_to_project invites a user to a project. Admin-only grants add
              admin_project_create/update and admin_billing_profile_create/update. Never present on a
              member or read-only connection.

  Consent     read only: whatsapp_contacts_list shows each contact's opt-in status and opt-out scope.
              No tool changes a contact's consent, clears a suppression list or overrides an opt-out.
              Do-not-call entries can only be ADDED (phoneLists_add, blacklist); removing one or
              editing a whitelist is a dashboard action.

  Money       invoices_generate / invoices_render_pdf / invoices_get_pdf_link create billing
              documents. There is NO payment, purchase, credit top-up, payout or transfer tool on this
              server. Money never moves through it.

  Calling     NONE. This server does not place, schedule, reschedule or dial a call; it takes no list
              of phone numbers and no schedule. Process simulators and tests (process_sim_*,
              process_test_*) are dry runs on sandbox leads — no real call or message is made.

## Authentication

OAuth 2.1 with PKCE and dynamic client registration — no API key. The first `/mcp` call opens
a browser for sign-in and consent. Access tokens last 15 minutes and refresh tokens rotate.
Revoke a client any time in Uservox under Account Settings -> MCP Connection.

## Other clients

Cursor, VS Code, claude.ai, ChatGPT, Codex CLI and Claude Desktop setups are documented at
https://docs.uservox.ai/essentials/mcp-clients

## Layout

```
.claude-plugin/marketplace.json          marketplace index
plugins/uservox-mcp/.claude-plugin/plugin.json   plugin manifest + mcpServers
plugins/uservox-mcp/.mcp.json            same server, for clients that read .mcp.json
```
