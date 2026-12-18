# uservox-mcp

Claude Code plugin that connects your AI client to the Uservox MCP server — leads, call
transcripts, analytics, agents and WhatsApp. Remote MCP over OAuth 2.1 with PKCE; no API key.

## Install

```
/plugin marketplace add girnarai/uservox-mcp
/plugin install uservox@uservox
```

(Override with `--scope user` to install for every project instead of just the current one.)

Then run `/mcp` and approve the consent screen in the browser tab that opens.
The plugin adds one remote server, `uservox`, at `https://mcp.uservox.ai/mcp`.

## Calls and recordings

Where call recording is enabled, Uservox voice calls are recorded for training and quality. The agent opens each call with a spoken
recording notice before the conversation continues, so the person called is told. The connector
itself does not create, start or stop a recording: it returns links to recordings that already exist
(`recordings_get_url`), and `transcription_create` (admin only) transcribes an existing call
recording. It cannot dial, listen live or delete a recording.

## What the tools can do — in plain words

Every tool is an explicit call made by the signed-in user's own AI client. The MCP server runs no
timers or background jobs of its own; a tool acts only when it is called. Some tools change settings
or queue work that Uservox's own services apply afterwards, such as send pacing, auto-replies,
call-quality sampling and asynchronous exports.

A read-only grant sees only the 89 read tools and none of the writes.

  Read        leads, call records, transcripts, summaries and recording links, agents, processes, FAQ sets, SOPs,
              WhatsApp templates / conversations / settings / contacts, phone lists, analytics,
              decisions, attempts, call quality; billing and admin reads on the grants that allow them.

  Write       the note on a lead (lead_update); agent prompts, metadata, clones and patched fields;
              process metadata and patched fields (do-not-call, opt-out blocking and calling-window
              settings are refused); FAQ sets; SOPs; decisions and their settings; saved searches;
              test cases and process tests; WhatsApp send pacing, routes, templates and auto-reply
              rules; phone-list entries; page configs; slot graphs; call-quality configuration and
              sampling. Every write is annotated as a write.

  Create      agents_clone and processes_clone (new copies), faq_sets_create, decisions_create,
              savedSearches_create, add_test_case / copy_tests / run_test_case / run_tests,
              process_test_create / process_test_update / process_test_run, slot_graph_create and
              slot_graph_attach_agent, pageConfigs_set, invoices_generate. These create records,
              copies or test cases, not calls or broadcasts.

  Send        anything that leaves the server by email, WhatsApp or Meta:
                invoices_send_email           emails ONE invoice (PDF + CSV) to the billing profile's
                                               recipient emails, or the Heroteck billing team when the
                                               profile has none; previews until confirm:true
                leads_export_async             queues ONE CSV export, emailed ONLY to the signed-in
                                               user's own account email (an email argument must match it)
                whatsapp_templates_send_test   ONE test WhatsApp message to ONE number; refused if that
                                               number has opted out of these messages
                users_invite_to_project        sends ONE project invite email
                admin_nad_create_dealer_account  ADMIN ONLY: creates one dealer project and its users,
                                               and emails each new user their login credentials
                admin_nad_share_credentials    ADMIN ONLY: emails the newly created dealer login email +
                                               password to one or more recipients named in the call

  Publish     whatsapp_templates_create submits one template to Meta for approval.
              whatsapp_templates_sync refreshes status, category and rejection reasons from the
              provider and removes locally the templates that were deleted upstream.

  Delete      faq_sets_delete (permanently deletes a FAQ set), whatsapp_templates_delete (deletes one
              language from Meta and locally), decisions_archive (archives a decision),
              leads_bulk_execute op=delete (leads by leadId, up to 5000, dry run by default),
              phoneLists_remove (a whitelist entry ONLY; blacklist entries are never removed), and the
              link/attachment tools agent_detach_sections, agent_unlink_parent, process_unlink_parent,
              slot_graph_detach_agent. Destructive calls are capped at 10 per minute.

  Access      users_invite_to_project adds a user to a project (change access). Admin-only grants add
              admin_project_create/update, admin_billing_profile_create/update,
              admin_nad_create_dealer_account and admin_nad_share_credentials. These admin tools are
              never present on a member or read-only connection.

  Pay         There is NO payment, purchase, credit top-up, payout or transfer tool on this server.
              Money never moves through it. invoices_generate / invoices_render_pdf /
              invoices_get_pdf_link create billing documents, and admin_credits_get /
              billing_credits_get_balance are read-only.

  Consent     A contact's opt-in/opt-out fields are not directly writable: no tool sets them. WhatsApp
  and do-     consent keywords, confirmation texts, the marketing cap and the default country code are
  not-call    dashboard-only; auto-reply rules answer typed text only. Do-not-call (blacklist) entries can only be ADDED or
              tightened to block more; they can never be removed or weakened. phoneLists_remove deletes
              a whitelist entry only; adding a whitelist entry is a dashboard action.

  Calling     NONE. This server does not place, schedule, reschedule or dial a call; it takes no list of
              phone numbers and no schedule. Process simulators and process tests (process_sim_*,
              process_test_*) are dry runs on sandbox leads. Conversation simulations (simulations_start)
              replay user turns against models and place no call; for staff, their tool webhooks can run
              live, while project admins are limited to recorded or stub webhooks.

Rate limits: 120 MCP requests per minute per caller, and 10 destructive calls per minute. Batch
JSON-RPC requests are rejected.

## Authentication

OAuth 2.1 with PKCE and dynamic client registration — no API key. The first `/mcp` call opens
a browser for sign-in and consent. Access tokens last 15 minutes and refresh tokens rotate.
Disconnecting a client revokes its refresh token, and any access token already issued expires within
15 minutes. Revoke a client under Uservox Account Settings -> MCP Connection.

## Other clients

Cursor, VS Code, claude.ai, ChatGPT, Codex CLI and Claude Desktop setups are documented at
https://docs.uservox.ai/essentials/mcp-clients

## Layout

```
.claude-plugin/marketplace.json          marketplace index
plugins/uservox-mcp/.claude-plugin/plugin.json   plugin manifest + mcpServers
plugins/uservox-mcp/.mcp.json            same server, for clients that read .mcp.json
plugins/uservox-mcp/README.md            this description, next to the manifest
```
