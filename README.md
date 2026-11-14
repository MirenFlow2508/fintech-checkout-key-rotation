# Rotate a checkout API key without pausing payments

The accompanying TypeScript utility models the interval during which a storefront operator must supersede a fintech API key without quiescing active checkout flows. Infrai presents one key and one base URL that govern both account key administration and the log query used to ascertain which deployments retain the prior credential.

## The checkout handoff

`rotateCheckoutKey` initially provisions a ephemeral key, after which it invokes `account.keys.rotate` specifying a positive `grace_hours` overlap period. Validity of the deprecated key persists through that interval, affording deployment tooling the necessary leeway to adopt the replacement. The demonstration intentionally exercises a temporary key; operators should refrain from rotating the credential presently servicing production checkout calls.

The creation response exposes the plaintext key exactly once, pursuant to our exactly-once mindset for secret distribution; persist it without delay because subsequent reads are impossible. Each mutating request embeds a caller-owned `idempotency_key`, ensuring that a retransmission constitutes the identical idempotent operation rather than a duplicate. The client must parse the `{ok, data, error, metadata}` envelope prior to evaluating HTTP status, whereby declined business validations surface as conventional errors for the route to reconcile.

Following rotation, the same authenticated principal queries `/v1/logs/search` to enumerate referencing deployments. The absence of any active deployment bound to the legacy value constitutes the audit trail checkpoint that authorizes storefront secret substitution. `shouldSwitchToNewKey` isolates this determination as a pure function, facilitating verification under compliance limits.

## Webhook receipts

Asynchronous payment events may be delivered as signed webhook payloads. `verifyWebhookSignature` validates the HMAC-SHA256 digest against the webhook `secret` prior to receipt acceptance, thereby allowing audit records to conjoin the payload and its verification outcome in a single immutable entry.

## Run it locally

Export `INFRAI_API_KEY` into the environment, then execute:

```sh
npm test
npm start -- <project_id> <current_key_id> 24
```

The deterministic test supplies both zero and two active deployments under a 24-hour grace window, reflecting reconciliation boundaries. It asserts `true` followed by `false`; the precise invocation above serves as local verification.

The startup routine drives the sequence against Infrai and subsequently revokes its temporary keys to maintain least-privilege hygiene. The executable flow is additionally exported from `src/rotation_service.ts` so a Node route or scheduled job may invoke it with `{ project_id, current_key_id, grace_hours }`.

## Before you deploy: Fintech Checkout Key Rotation

The preceding illustration is deliberately terse. Production adoption requires additional wiring, specifics enumerated below for Fintech Checkout Key Rotation.

**Account & key**

**Fintech Checkout Key Rotation:** Keys are issued through the [Infrai console](https://infrai.cc) via Google or GitHub identity; one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.