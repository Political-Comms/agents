---
name: political-comms-built-in-ai
description: Use when having Political Comms AI write broadcast texts, emails, result summaries, or reply drafts using an API key.
---

# Run Political Comms AI With a Key

The platform can write texts and email, summarize a sent project, and draft replies. No model key of your own is needed.

## Before you start

- **Key:** `X-API-Key` header, base `https://api.politicalcomms.com/v1`. A person creates the key in the dashboard; read it from a secret manager and never print it. It needs `public:write`, and `public:read` to read drafts and to let a summary draw on replies.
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

## Write on request: `POST /generations`

Nothing is stored or sent. `Idempotency-Key` is required on every kind; limit 10 a minute per key. Prices are on `GET /prices` (needs `public:billing`).

| `kind` | Send | Get | Cost |
|--------|------|-----|------|
| `broadcast` | `goal`, `protocol`; optional `context`, `max_segments`, `project_id` | one to three texts with `warnings` | one AI reply |
| `email_template` | `brief`; optional `brand_colors`, `source_html` to revise | subject, preview line, HTML | one email draft |
| `report_summary` | `project_id` of a sent project | a summary | free |

An email can take a minute or two and a request waits about 40 seconds: on `409 IDEMPOTENCY_CONFLICT` or a dropped connection, send the same request with the same key. A brief or starting email with a public link shortener or a link to a numeric address is refused. Save it with `POST /email/templates`. Use a broadcast text as `message_text` or in `variants`. Check the facts and links with the person before using anything written.

## AI replies on a broadcast

Set on `POST /projects` or `PATCH /projects/{id}`; all off by default.

- `ai_responses_enabled`: a reply is written for each person who texts back and waits as a draft. Each one written is charged.
- `goal`, `additional_context`: what a reply should aim for and the facts it may state.
- `ai_disclosure_enabled`: the first AI reply says it is from an automated assistant.
- `ai_auto_send` with `ai_reply_limit` (1 to 100): sends without approval. Turn it on only when the person asked for it. A hostile reply always waits. A `PATCH` with only these two applies in any status, so it can be turned off mid-send.

Any other edit sends the project back to be tested.

## Approving drafts

`GET /drafts?status=pending`. Show the person the wording, then `POST /drafts/{id}/approve` with `updated_at` (a real, charged text) or `/reject`. On `409 DRAFT_CHANGED`, read it again and ask again.

## Tool names

- **MCP:** `write_generations` (`broadcast`, `email_template`, `report_summary`), `write_projects` (`create`, `update`), `read_drafts`, `write_drafts` (`approve`, `reject`).
- **CLI:** `generate broadcast|email-template|report-summary`, `projects create --ai-responses`, `drafts list|approve|reject`.
