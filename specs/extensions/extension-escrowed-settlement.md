# Escrowed Settlement Extension (DRAFT)

**Status:** Draft proposal. Not part of x402 v1/v2. Wire shape may change.

## 1. Overview

The Escrowed Settlement Extension lets a resource server advertise, inside a
normal `402 Payment Required` response, that payment for a higher-value or
deliverable-based resource is settled through a third-party escrow agreement
instead of (or in addition to) an immediate transfer. The `accepts[]` entry
points at an agreement template/URI; the client funds the agreement; the
server verifies the funded agreement before delivering; release follows the
agreement's conditions (milestone acceptance, time lock, arbiter decision, or
veto window), not the server's unilateral capture.

Typical use: an agent buys a $25 research report, a data pull that takes an
hour, or a subcontracted task. Paying up front with `exact` gives the buyer no
recourse if nothing is delivered; paying after delivery gives the seller no
assurance. Escrowed settlement is the middle path x402 currently lacks.

## 2. Relation to existing schemes

- `exact` — immediate, unconditional transfer. No delivery condition.
- `upto` — authorizes a maximum, settles actual usage. Still unconditional
  once usage is metered by the seller.
- `auth-capture` — seller holds, then captures/voids/refunds. The release
  decision stays with the seller (or its facilitator).
- **This extension** — funds sit in a neutral agreement; release is governed
  by conditions both parties accepted before funding, optionally with an
  independent arbiter and a buyer veto window. It composes with `exact` for
  the funding leg; it does not replace any scheme.

## 3. Advertisement (server → client, in the 402 response)

A server MAY add an `accepts[]` entry with `"scheme": "exact"` (funding leg)
and an `extensions.escrowedSettlement` object:

```json
{
  "x402Version": 2,
  "resource": { "url": "https://api.example.com/deep-report", "mimeType": "application/json" },
  "accepts": [
    {
      "scheme": "exact",
      "network": "eip155:8453",
      "amount": "25000000",
      "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",
      "payTo": "0xEscrowAgreementOrFactoryAddress",
      "maxTimeoutSeconds": 3600,
      "extra": { "name": "USD Coin", "version": "2" }
    }
  ],
  "extensions": {
    "escrowedSettlement": {
      "version": "0.1",
      "provider": "timotheia",
      "agreementTemplateUri": "https://timotheia.com/agreement-template/<id>",
      "beneficiary": "0xSellerWallet",
      "releaseConditions": ["milestone-acceptance", "veto-window"],
      "vetoWindowSeconds": 86400,
      "arbiter": "0xArbiterOrNull",
      "termsHash": "0x<sha256 of canonical terms JSON>",
      "expiresAt": "2027-01-01T00:00:00Z"
    }
  }
}
```

### Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `version` | string | Yes | Extension version, `"0.1"` |
| `provider` | string | Yes | Escrow provider identifier (open registry, lowercase) |
| `agreementTemplateUri` | string (URI) | Yes | Where the client creates/funds the agreement |
| `beneficiary` | string | Yes | Final seller wallet; MUST differ from the escrow `payTo` unless the agreement contract itself is the beneficiary vault |
| `releaseConditions` | string[] | Yes | One or more of `milestone-acceptance`, `time-lock`, `arbiter-decision`, `veto-window`, `delivery-proof` |
| `vetoWindowSeconds` | integer | If `veto-window` | Buyer veto period after delivery claim |
| `arbiter` | string \| null | If `arbiter-decision` | Independent arbiter address/identifier |
| `termsHash` | string | Yes | Hash binding resource URL, amount, asset, beneficiary, and conditions |
| `expiresAt` | string (RFC 3339) | Yes | Advertisement expiry; clients MUST NOT fund after it |

## 4. Flow

1. Client requests the resource; server replies `402` with the extension.
2. Client verifies: amount/asset match its intent, `beneficiary` is the
   seller it expects, `termsHash` recomputes from the advertised terms,
   `expiresAt` is in the future.
3. Client creates and funds the agreement at `agreementTemplateUri`
   (provider-specific API/contract call), obtaining an `agreementId`.
4. Client retries the resource request with the usual `PAYMENT-SIGNATURE`
   header for the funding leg **plus** `X-ESCROW-AGREEMENT: <provider>:<agreementId>`.
5. Server verifies with the provider (API or on-chain read): agreement is
   funded, amount ≥ advertised amount, beneficiary matches, terms hash
   matches, agreement not already consumed for another resource.
6. Server delivers the resource (or starts the job and returns a job handle).
7. Release follows the agreement conditions. The server SHOULD return the
   agreement URI in the settlement response so the buyer can track release,
   veto, or dispute.

## 5. Verification requirements (normative)

- Servers MUST bind one agreement to one resource delivery; replaying the
  same `agreementId` for a second delivery MUST be rejected unless the terms
  explicitly allow multi-delivery.
- Clients MUST NOT fund an agreement whose `beneficiary` or amount differs
  from the `accepts[]` entry they selected.
- The `termsHash` MUST cover at least: resource URL, amount, asset, network,
  beneficiary, release conditions, and expiry. Any mismatch = do not fund /
  do not deliver.
- Providers SHOULD expose a public, unauthenticated read of agreement state
  (funded / delivered / released / refunded / disputed) so either party — and
  third-party reputation systems — can verify without trusting the seller.
- Escrow MUST NOT be advertised for amounts where the provider fee exceeds
  the amount; servers SHOULD keep an `exact` entry alongside for small calls.

## 6. Security considerations

- **Bait-and-switch beneficiary:** mitigated by `termsHash` + client check.
- **Fake provider:** `provider` is a claim, not proof. Clients SHOULD keep an
  allowlist of providers and verify the agreement contract/URI domain.
- **Delivery ambiguity:** conditions like `milestone-acceptance` need an
  objective acceptance test in the terms; vague terms move the dispute to the
  arbiter, they do not remove it.
- **Expiry races:** funding near `expiresAt` can strand funds in an agreement
  the server no longer honours; providers SHOULD auto-refund unfunded/expired
  agreements.
- **Privacy:** agreement URIs are public evidence of a commercial relation;
  parties who need confidentiality should use hashed terms with off-chain
  disclosure.

## 7. Reference examples

See `examples/escrowed-settlement/` for a minimal server advertisement and a
client verification sketch. They are illustrative, not production code.

## 8. Open questions

- Should `scheme: "escrowed"` be a first-class scheme instead of an extension
  over `exact`? Extension-first keeps v2 compatibility; a scheme may follow
  if adoption warrants.
- Provider registry governance: who lists providers, and how are they removed?
- Standard agreement-state vocabulary across providers (funded/delivered/
  released/refunded/disputed) for reputation import.
