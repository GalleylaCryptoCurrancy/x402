# Escrowed Settlement — reference examples (DRAFT, illustrative)

Companion to `specs/extensions/extension-escrowed-settlement.md`.
Pseudocode in TypeScript style; no production dependencies.

## Server: advertise escrow for a $25 deliverable, keep `exact` for small calls

```ts
app.get("/deep-report", async (req, res) => {
  const agreementId = parseEscrowHeader(req.headers["x-escrow-agreement"]);
  if (!agreementId) {
    return res.status(402).json({
      x402Version: 2,
      resource: { url: "https://api.example.com/deep-report", mimeType: "application/json" },
      accepts: [{
        scheme: "exact", network: "eip155:8453", amount: "25000000",
        asset: USDC_BASE, payTo: ESCROW_FACTORY, maxTimeoutSeconds: 3600,
        extra: { name: "USD Coin", version: "2" },
      }],
      extensions: { escrowedSettlement: {
        version: "0.1", provider: "timotheia",
        agreementTemplateUri: "https://timotheia.com/agreement-template/<id>",
        beneficiary: SELLER_WALLET,
        releaseConditions: ["milestone-acceptance", "veto-window"],
        vetoWindowSeconds: 86400, arbiter: null,
        termsHash: termsHash({ url, amount: "25000000", beneficiary: SELLER_WALLET }),
        expiresAt: new Date(Date.now() + 3600_000).toISOString(),
      }},
    });
  }
  // Verify before delivering: funded, amount, beneficiary, terms, not consumed.
  const agr = await provider.getAgreement(agreementId); // public read
  if (!agr.funded || agr.amount < 25_000_000n || agr.beneficiary !== SELLER_WALLET
      || agr.termsHash !== expectedTermsHash || agr.consumed) {
    return res.status(402).json({ error: "escrow agreement does not match terms" });
  }
  await provider.markConsumed(agreementId, req.id);
  return res.json(await buildReport(req.query));
});
```

## Client: verify terms before funding anything

```ts
const offer = (await fetch(url)).json();           // 402 body
const esc = offer.extensions?.escrowedSettlement;
assert(esc && new Date(esc.expiresAt) > new Date());
assert(esc.beneficiary === expectedSeller);         // no bait-and-switch
assert(esc.termsHash === termsHash({ url, amount: offer.accepts[0].amount,
                                     beneficiary: esc.beneficiary }));
assert(ALLOWED_PROVIDERS.has(esc.provider));        // provider is a claim
const agreementId = await fundAgreement(esc.agreementTemplateUri, offer.accepts[0]);
const report = await fetch(url, { headers: {
  "X-ESCROW-AGREEMENT": `${esc.provider}:${agreementId}`,
}});
```

## What this does not do

- It does not move funds by itself; the provider agreement does.
- It does not guarantee delivery quality; it guarantees the money only moves
  under the conditions both sides saw before funding.
