---
name: political-comms-send-text
description: Use when sending an SMS or MMS text project through Political Comms, from loading a contact list through estimate, test, schedule, and results.
---

# Send a Text Project

A project is a message, an audience and a sender. Nothing sends until it is tested and then scheduled or started.

## Before you start

- **Key:** `X-API-Key` header, base `https://api.politicalcomms.com/v1`. A person creates the key in the dashboard; read it from a secret manager and never print it. It needs `public:read` and `public:write`, and an approved sender (see `political-comms-register-sender`).
- **Spec:** <https://docs.politicalcomms.com/api-reference/openapi.json> is the source of truth for fields. Never fabricate endpoints or fields.
- **Tools:** the SDKs, `npx @political-comms/cli` (commands that spend, send or delete need `--yes`) and `npx -y @political-comms/mcp` (writes need `confirm: true`). Set `--yes` or `confirm: true` only when the person asked for that action.
- **Writes:** send an `Idempotency-Key`. Errors are `{ error, code, correlationId }`: branch on `code` and the HTTP status.

## Before you spend money or send

- **Retrying a charge.** Adding funds (`POST /balance/add-funds`), buying a domain (`POST /domains` with `purchase: true` and `expected_total`) and writing an email (`POST /generations` with `kind: email_template`) need an `Idempotency-Key` you choose and keep. After a timeout, a `409 IDEMPOTENCY_CONFLICT` or an unconfirmed answer (such as `502 PAYMENT_UNCONFIRMED`), send the same request again, unchanged, with the same key. A new key can charge twice.
- **Price check.** A domain purchase without `expected_total` answers with the price and buys nothing. Send no `Idempotency-Key` on that call; the purchase gets a key of its own.
- **Billing permission.** Adding funds, changing auto-recharge (`PATCH /balance`) and listing prices (`GET /prices`) need a key with `public:billing`, which is granted only with `public:write`, so a read-only key cannot list prices.
- **Registration.** Submitting a brand, 10DLC campaign, Campaign Verify request or toll-free verification sends it to a carrier or registry. Brand, campaign and Campaign Verify submits charge a fee (so does vetting with `type: external`); a toll-free submit is free. Confirm with the person before any of them.
- **One recipient.** To send to one person at a time, use a triggered project (`POST /projects/{id}/recipients`). Broadcast and survey projects send to lists and tags.
- **Deleting.** The MCP server exposes no tool that deletes, releases or removes; use the SDK, the command line tool or the API.
- **Dashboard only.** Agreements and first-time account setup stay in the dashboard. A person types every card: in the dashboard, or on the page from `POST /balance/card-link`.

## Steps

1. **Ids.** `GET /organizations`, `GET /campaigns` (`sendable: true`; keep `id` and `brand_id`), `GET /phone-numbers`.
2. **List.** `POST /contact-lists/import` with `list_name`, `phone_column` and either `source_url` (HTTPS CSV) or `upload_id` (from `POST /uploads`; send the file to the returned URL without your API key). Poll `GET /contact-lists/{id}` until `import.status` is `ready`. Only load contacts the person may text.
3. **Price.** `POST /projects/estimate` saves and sends nothing. Show `total_recipients` and `estimated_cost_cents`.
4. **Create.** `POST /projects` with `organization_id`, `name`, `protocol`, `message_text`, `brand_id`, `campaign_id`, `phone_number_ids`, and `contact_list_ids` or `tag_ids`. Toll-free takes `channel: toll-free` and `toll_free_verification_id` instead of brand and campaign. Public link shorteners are refused.
5. **Check.** `GET /projects/{id}/send-check`. Show every warning with its `fix`; warnings never block.
6. **Test.** `POST /projects/{id}/test` sends real, charged texts to `test_contacts`. Numbers ending 555-0100 through 555-0199 never reach a phone.
7. **Status.** `GET /projects/{id}` until `ready`. If `awaiting_approval`, the person decides: `POST /projects/{id}/approve` or `/reject`. Do not approve on your own. `409 PROJECT_APPROVERS_PENDING` means a required email approver has not said yes: wait for them, or have an admin remove that approver.
8. **Schedule.** Confirm the audience size, cost, wording and time with the person, then `POST /projects/{id}/schedule` with `scheduled_at` (with a UTC offset) and `scheduled_timezone`, inside the sending window.
9. **Follow.** `GET /projects/{id}/stats`. Watch for `paused` and its `pause_reason`, not only `completed`. `POST /projects/{id}/pause` stops a send; scheduling again resumes it.

`402` or an `INSUFFICIENT_BALANCE` code means nothing was sent: `GET /balance`, and ask before adding funds.

## One person at a time

Create a project with `type: triggered` and `"trigger": { "source": "api" }`, test it, `POST /projects/{id}/start`, then `POST /projects/{id}/recipients` with `phone_number` and an `occurrence_id`.

## Tool names

- **MCP:** `write_contact_lists` (`import`, `create_upload`), `read_projects` (`estimate`, `send_check`, `detail`, `stats`), `write_projects` (`create`, `test`, `approve`, `schedule`, `pause`, `start`, `add_recipient`).
- **CLI:** `projects estimate|create|send-check|test|schedule|pause|stats`, `uploads create`. Importing a list is a script against the SDK or API.
