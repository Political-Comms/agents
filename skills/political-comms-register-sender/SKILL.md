---
name: political-comms-register-sender
description: Use when registering a sender for political texting with Political Comms, including a 10DLC brand and campaign, Campaign Verify, toll-free verification, and buying numbers.
---

# Register a Texting Sender

Nothing can be texted until a sender is approved: a 10DLC brand and campaign with its numbers, or a verified toll-free number.

## Before you start

- **Key:** `X-API-Key` header, base `https://api.politicalcomms.com/v1`. A person creates the key in the dashboard; read it from a secret manager and never print it. It needs `public:read` and `public:write`; 10DLC or toll-free must be enabled for the organization (`403 ENTITLEMENT_REQUIRED`) and account setup finished (`403 ONBOARDING_INCOMPLETE`). Both need a person.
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

## How every registration works

Create saves a free draft, update changes it, and submit sends it for review. No field is filled from the organization's profile: ask the person for the legal name, EIN, address and contacts, and never invent them. Before each submit, show what will be sent and what it costs (`GET /prices`), and get a yes.

## 10DLC

1. **Campaign Verify** (political committees). `POST /campaign-verify-requests`, then `POST /campaign-verify-requests/{id}/submit` (charged). After review, about one business day, a PIN goes to the filing contact: ask the person for it and call `POST /campaign-verify-requests/{id}/verify-pin`. A verification issued elsewhere is imported free with `token` and `brand_id`. Tokens are secrets, and `token` reads as `null` everywhere except the `verify-pin` answer (`token_last4` elsewhere): store it from there, or call `verify-pin` again on the verified request. A `422 CAMPAIGN_VERIFY_INCOMPLETE` on submit names what is missing; its `error` says whether a fee already paid is held, and the next submit does not charge it again.
2. **Brand.** `POST /brands` (with `campaign_verify_request_id` when you have one), then `POST /brands/{id}/submit` (charged; a refused brand is refunded). A political brand must be vetted before it can have a campaign: read `vetting_status`, and apply a Campaign Verify token free with `POST /brands/{id}/vet` and `type: existing` (a token already on another brand is refused).
3. **Campaign.** `POST /campaigns`, then `POST /campaigns/{id}/submit` (charged: three months of the campaign fee, one for `POLITICAL`; the monthly fee then renews). A refusal costs nothing: fix it and submit with a new `Idempotency-Key`.
4. **Wait** until `GET /campaigns/{id}` shows `sendable: true`. `status: active` alone is not enough.
5. **Numbers.** `GET /phone-numbers/available`, then `POST /phone-numbers` with `numbers` and `campaign_id` (charged).

## Toll-free

Buy the numbers first (`POST /phone-numbers`, charged), then `POST /toll-free-verifications` and `POST /toll-free-verifications/{id}/submit` (free, goes to the carrier). A `Political` use case needs a current Campaign Verify token (the one saved from the `verify-pin` answer). If a submit ended without an answer, submit again: the earlier request is updated, not repeated.

## Following a review

Subscribe a webhook endpoint to `brand.status_changed`, `campaign.status_changed`, `campaign_verify_request.status_changed` and `toll_free_verification.status_changed` rather than polling. Read `status_reason` (toll-free: `rejection_reason`) on a refusal. On a `502` from a submit, do not loop: read the resource, and follow what the operation's description says before submitting again.

## Tool names

- **MCP:** `write_campaign_verify_requests` (`create`, `submit`, `verify_pin`), `write_brands` and `write_campaigns` (`create`, `submit`), `write_toll_free_verifications` (`create`, `submit`), `write_phone_numbers` (`buy`), and the matching `read_` tools.
- **CLI:** `campaign-verify create|submit|verify-pin`, `brands create|submit|vet`, `campaigns create|submit`, `toll-free-verifications create|submit`, `phone-numbers available|create`. Request bodies go in `--data-file`.
