# Groundbase MCP Server

[![Groundbase MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.groundbasecrm.mcp/groundbase/badges/score.svg)](https://glama.ai/mcp/connectors/com.groundbasecrm.mcp/groundbase)

Connect Claude, Cursor, or any MCP client to [Groundbase](https://groundbasecrm.com), a CRM for solo operators and small teams, from $19 a month.

This is a **remote** MCP server. Most clients point at a URL and authenticate, with nothing to install or run. For a client that can only start a local process, this repo also holds a small local bridge to the same server: see [Run it locally](#run-it-locally-stdio).

## What makes it different

Most CRM MCP servers expose records. You can list contacts, create a deal, update a property, log that a call happened. Useful, but your AI can only look and file.

Groundbase exposes **actions**:

- `sms_send` dispatches real text messages (now or scheduled) through your own Twilio account
- `email_send` sends
- `campaigns_manage` starts a drip that stops for anyone who replies
- `workflows_run_now` fires an automation
- `invoices_send` emails an invoice
- `voicemail_drops_drop` leaves a voicemail

So "text the twelve people who went quiet after a demo" ends with twelve messages sent, not twelve drafts to copy somewhere else.

## Connection details

| | |
|---|---|
| Endpoint | `https://mcp.groundbasecrm.com/mcp` |
| Transport | Streamable HTTP |
| Protocol version | `2025-06-18` (also `2025-03-26`, `2024-11-05`) |
| Auth | OAuth 2.1, or a Groundbase API key |
| Tools | 59 |

Health check: [`https://mcp.groundbasecrm.com/health`](https://mcp.groundbasecrm.com/health)

## Requirements

An active Groundbase account. $19/month (or $199/year) for one person, $39/month (or $349/year) for a team of up to 5, 14-day free trial with no card needed. On a team, each person connects their own AI. SMS and voice require you to connect your own Twilio account, and email requires your own Resend account, so those costs are billed to you directly by those providers with no markup from us.

## Setup

### Claude Desktop

Settings, then Connectors, then Add custom connector. Use:

```
https://mcp.groundbasecrm.com/mcp
```

You will be taken through an OAuth flow to authorize access to your Groundbase account.

### API key alternative

If your client does not support OAuth, generate a key in Groundbase under **Settings → AI integrations** and send it as a bearer token:

```
Authorization: Bearer gbm_your_key_here
```

### Other clients

Any client that speaks Streamable HTTP works. Configuration differs by client, so check your client's documentation for adding a remote MCP server by URL.

### Run it locally (stdio)

Some MCP clients cannot connect to a remote server: they start a program on your computer and talk to it over stdin and stdout. For those, [`server.mjs`](server.mjs) in this repo is a local bridge. It speaks MCP on stdio and passes every tool call to the hosted server above with your API key. It has no dependencies (Node 18 or newer), stores nothing, and contacts nothing but `mcp.groundbasecrm.com`.

1. Create a key in Groundbase under **Settings → AI integrations**.
2. Clone this repo.
3. Add it to your client's configuration:

```json
{
  "mcpServers": {
    "groundbase": {
      "command": "node",
      "args": ["/path/to/groundbase-mcp-docs/server.mjs"],
      "env": { "GROUNDBASE_API_KEY": "gbm_your_key_here" }
    }
  }
}
```

Or with Docker:

```
docker build -t groundbase-mcp .
docker run -i --rm -e GROUNDBASE_API_KEY=gbm_your_key_here groundbase-mcp
```

With a key set, the tool list and every result come from the hosted server, so they are always current. With no key the bridge still starts and lists the tools from [`tools.json`](tools.json), a copy of what `tools/list` returns to a customer account, and every tool call answers that no key is set. That is what a directory's automated check sees; it is not a way to use Groundbase without an account.

`node test.mjs` runs the bridge's own checks.

## Tools

62 tools, as `tools/list` returns them to a customer account. Each area has a read tool and a `_manage` tool whose `action` says what to do; sending, booking, dropping a voicemail and running a workflow are tools of their own, so a client can tell them apart.

| Area | Tools |
|---|---|
| Contacts, companies, deals | `contacts_list` (filters: tag, company, unsubscribed, sort; `deleted`; `duplicates`), `contacts_manage` (create, update, delete, merge, restore, bulk_update), `companies_list`, `companies_manage` (create, update, delete, restore), `deals_list`, `deals_manage` (create, update, delete, restore), `deal_stages_list`, `deal_stages_manage` (create, update, delete) |
| Tasks, notes, addresses | `tasks_list`, `tasks_manage` (create, update, delete), `notes_list`, `notes_manage`, `addresses_manage` (list, create, update, delete) |
| Tags, custom fields, saved views | `tags_list`, `tags_manage` (create, update, delete, apply to contacts, companies or deals), `custom_fields_list` (and merge tags), `custom_fields_manage` (create, update, delete, set_value), `saved_views_list`, `saved_views_manage` (create, update, delete) |
| SMS | `sms_send`, `sms_list` (the inbox; by phone or contact; scheduled), `sms_manage` (cancel_scheduled, delete_thread), `missed_call_text` (text-back to unanswered callers) |
| Email | `email_send`, `email_draft_save` (leaves an email in Drafts for the user to review and send; sends nothing), `email_message_delete` (cancels a scheduled email, deletes a draft or a failed send), `email_read` (threads, thread, accounts), `email_thread_update` (read / unread, folder) |
| Do-not-contact lists | `suppressions_manage` (channel email or sms: list, add, remove) |
| Templates | `templates_list`, `templates_manage` |
| Campaigns and sending | `campaigns_manage`, `campaigns_analytics`, `sending_settings`, `resend_manage` |
| Invoicing | `invoices_list` (by customer, status, text; payments, credit notes, repeat schedule), `invoices_manage` (save_draft, issue, send, void, public_link, credit_note, send_credit_note, void_credit_note, recurring), `invoice_payments_manage` (record, reverse), `invoice_items_manage`, `billing_profiles_manage`, `invoice_settings` |
| Quotes | `quotes_list`, `quotes_manage` (save_draft, issue, send, record_outcome, convert, void, public_link) |
| Time tracking | `time_list`, `time_manage` (start, stop, log, update, delete, bill, unbill) |
| Documents | `documents_manage` (list, get, templates, send, remind, link, text, void, remove) |
| Forms | `forms_manage` |
| Scheduling | `meeting_types_list`, `meeting_types_manage` (create, update, delete), `meetings_book` (slots, book) |
| Automation | `workflows_list`, `workflows_manage` (create, update, delete), `workflows_run_now`, `inbound_webhooks_manage` (with delivery history and token rotation), `outbound_webhooks_manage` (with delivery history, retry and test) |
| Calls and voicemail drops | `calls_list`, `phone_status` (numbers and Twilio balance), `voicemail_drops_list`, `voicemail_drops_manage` (create, update, delete), `voicemail_drops_drop` |
| Context | `activity_list`, `dashboard_summary` (and the pipeline) |

**Voiding an invoice with money on it.** `invoices_void` will not void an issued invoice that has payments or credit notes recorded on it: the call fails with `409 INVOICE_HAS_PAYMENTS`. Ask the user, and only after they confirm, call again with `confirm_paid: true`. Voiding never refunds or notifies anyone; the payments stay recorded.

**What is not a tool.** Card refunds and importing are done in the Groundbase app, as are connecting Twilio, a mailbox, Resend or Google Calendar, changing the Resend connection (`resend_manage` reads its status and domains only), and the subscription. Credit notes, repeat invoices, merging contacts and putting logged time on an invoice are tools (see the table above).

**Activity feed.** Changes to contacts, companies, deals, tasks, notes, texts, invoices, quotes, payments and time entries write an activity row, as they do from the app; rows are not marked as coming from an AI client. Changes to tags, templates, campaigns, workflows and webhooks, and emails sent with `email_send`, write none.

Every older tool name (for example `contacts_create`, `invoices_send`, `time_timer_start`, `contacts_get`) still answers calls with the same arguments; it is no longer listed.

Call `tools/list` against the endpoint for the full schema. Each tool carries MCP annotations (read-only, destructive, reaches outside the account), so a client can ask before anything that deletes or sends. Arguments are checked against the schema before anything runs.

## What the tools can do, in plain words

These tools act on a real account, so here is everything they can do beyond reading and filing.

**Send to other people.** Texts (`sms_send`, `missed_call_text`), emails (`email_send`), email and text campaigns (`campaigns_manage`), invoices, quotes and credit notes by email (`invoices_manage`, `quotes_manage`), payment receipts (`invoice_payments_manage`), documents to sign and their reminders (`documents_manage`), meeting invitations (`meetings_book`), a pre-recorded voicemail (`voicemail_drops_drop`), and whatever a workflow or outgoing webhook the user set up sends (`workflows_run_now`, `workflows_manage`, `outbound_webhooks_manage`). Each of these is marked as reaching outside the account, so a client can ask the user before it runs.

**Publish.** A booking page for a meeting type (`meeting_types_manage`), a lead form (`forms_manage`), and a link that lets anyone who has it view and pay an invoice or accept a quote (`public_link` on `invoices_manage` and `quotes_manage`; the same action revokes it).

**Delete.** Contacts, companies, deals, tasks, notes, addresses, tags, templates, custom fields, saved views, deal stages, meeting types, forms, workflows, webhooks, voicemail drops, saved invoice items, billing profiles, time entries, text threads, scheduled texts and emails, and draft emails. Deleted contacts, companies and deals sit in Recently deleted for 30 days and can be restored; treat every other deletion as permanent. Every deleting tool is marked destructive. An issued invoice or quote can be voided.

**Spend money.** No tool charges a card, refunds one or moves money. Sending texts and dropping a voicemail use the user's own Twilio account, and campaign email uses their own Resend account, at those providers' rates. `invoice_payments_manage` only writes down a payment the user took elsewhere.

**Change access.** No tool creates a sign-in, invites or removes a teammate, changes a role, or creates an API key. A tool can create or rotate the secret address of an incoming webhook (`inbound_webhooks_manage`), and create or revoke the public invoice and quote links above. On a team, each person connects with their own login and the tools see only what that person's role allows.

**Phone calls and AI voices.** No tool lets an AI speak to anyone on a call, and no tool places a live call. `voicemail_drops_drop` plays a clip the user recorded or uploaded themselves, in their own voice, onto a voicemail box; it hangs up if a person answers.

**Recording.** No tool records, watches or listens to anyone. `calls_list` reads the call history, including voicemails callers chose to leave and their transcripts. Recording two-way calls is a switch in the Groundbase app that is off by default and that no tool can turn on; when the user turns it on, telling the other person is their responsibility, as the help centre says.

## Security

- Every tool call is scoped to the authenticated account. There is no cross-account access.
- Both API keys and OAuth authorizations are listed and revocable at **Settings → AI integrations**. Revoking takes effect on the next request.
- The server holds no CRM data of its own. It authenticates you and forwards each call to the Groundbase API.
- A client can revoke its own token at `https://mcp.groundbasecrm.com/revoke` (RFC 7009).
- Sends are limited per account per hour through an AI connection or API key: 100 texts and emails, 10 campaign launches or bulk sends, 30 manual workflow runs; at most 50 recipients per email and 500 contacts per tag change.

## Docs and support

Full documentation: [groundbasecrm.com/mcp](https://groundbasecrm.com/mcp)

Questions, bugs, or a tool you wish existed: open an issue here, or email **mcp@groundbasecrm.com**. Groundbase is built and maintained by one person, so you will be talking to the person who wrote it.

## Note on this repository

This repo is documentation and issue tracking for a hosted service, plus the local bridge described above (`server.mjs`, `tools.json`, `Dockerfile`). The files in this repo are under the [MIT License](LICENSE). The hosted server's own source is not open source and is not covered by it. If you are looking for the endpoint, it is at the top of this file.
