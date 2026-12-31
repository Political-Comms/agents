---
name: political-comms-send-email
description: Use when sending an email campaign through Political Comms, including the sending domain, sender, list, template, test send, approval, schedule, and report.
---

# Send an Email Campaign

An email campaign needs a verified sending domain, an active sender, an audience and a test of its current content.

## Before you start

- **Key:** `X-API-Key` header, base `https://api.politicalcomms.com/v1`. A person creates the key in the dashboard; read it from a secret manager and never print it. It needs `public:read` and `public:write`; email writes need the email entitlement (`403 ENTITLEMENT_REQUIRED`, not a bad key; do not retry).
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

1. **Domain.** Check `GET /email/domains`. To add one: `POST /email/domains`, give the person the `dns_records` to publish, `POST /email/domains/{id}/verify`, and wait for `status: active`.
2. **Sender.** `POST /email/senders` (`email_domain_id`, `from_local_part`, `from_name`, `reply_to`; a `physical_address` and any disclaimer before it can send), then `PATCH /email/senders/{id}` with `{"status":"active"}`. Ask the person for the address and disclaimer wording.
3. **Audience.** `POST /contact-lists/import` with `list_name` and `email_column`, from `source_url` or `upload_id`; poll until `email.status` is `ready`. Or use `tag_ids`, or a segment's `segment_id`.
4. **Content.** `POST /email/templates`, or send `subject` and `html` on the campaign. To have it written, `POST /generations` with `kind: email_template` and `brief` (charged one email draft; keep the key). Read `lint` on a template: errors block scheduling.
5. **Create.** `POST /email/campaigns` with `name`, `sender_identity_id`, and `list_ids` or `tag_ids`.
6. **Test.** `POST /email/campaigns/{id}/test` with 1 to 5 addresses in `to`. Real, charged email. An empty `sent` means nothing was tested.
7. **Approve.** If `status` is `awaiting_approval`, the person decides; then `POST /email/campaigns/{id}/approve`.
8. **Schedule.** Read `blocked` on `GET /email/campaigns/{id}`, confirm the audience and time with the person, then `POST /email/campaigns/{id}/schedule` (no `scheduled_at` sends now). A `200` does not always mean scheduled: read `status`.
9. **Report.** `GET /email/campaigns/{id}/stats`, `/report`, `/recipients`.

Changing the content, sender or audience of a scheduled campaign returns it to `draft`: test and schedule again. `/pause`, `/resume` and `/unschedule` control a send. Editing a paused campaign that requires approval clears the approval: test the new version, let the person decide, `POST /email/campaigns/{id}/approve` (it stays paused), then `/resume`. Until then resume answers `409 EMAIL_CAMPAIGN_APPROVAL_REQUIRED`. Unsubscribes and suppressions always apply; lift one only when the person on it asked to hear from you again. There is no inbound email and no A/B testing.

## One person at a time

Create the campaign with a `trigger` of `source: api` instead of an audience, test it, schedule it with no `scheduled_at`, then `POST /email/campaigns/{id}/recipients`.

## Tool names

- **MCP:** `write_email_domains`, `write_email_senders` (`create`, `set_status`), `write_contact_lists` (`import`), `write_email_templates`, `write_generations` (`email_template`), `write_email_campaigns` (`create`, `test`, `approve`, `schedule`, `pause`, `add_recipient`), `read_email_campaigns`.
- **CLI:** `email domains|senders|templates|campaigns ...`, `generate email-template`. Creating and scheduling a campaign is a script against the SDK.
