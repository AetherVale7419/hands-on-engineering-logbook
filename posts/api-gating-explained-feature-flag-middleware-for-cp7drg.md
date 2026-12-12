# API Gating Explained — Feature Flag Middleware for Reversible Logistics Pricing

| Decision | Pick this when | Recovery boundary to establish |
| --- | --- | --- |
| Server middleware with a REST lookup | One logistics pricing rule needs a boolean gate | Cache lifetime and fallback belong to the application |
| LaunchDarkly | You want to evaluate dedicated feature management | Verify how the integration receives a disabled flag |
| Unleash | Deployment ownership matters to the flag decision | Verify who operates delivery and recovery |
| ConfigCat | You want another dedicated flag-service candidate | Verify the deployed SDK's refresh and fallback settings |

Choose a short server-side flag check when a new freight pricing rule can safely fall back to the established calculation. TL;DR: Express middleware can gate an API route or select its pricing branch, but rollback safety depends on how long an enabled decision survives in cache and what happens when the next lookup cannot complete. Keep authorization on the server.

Start with recovery. Disabling a flag can change future decisions; it does not reverse a shipment quote that a customer has already accepted. That distinction should drive the integration before you choose a control plane.

## How should middleware check a feature flag before API route gating?

Diagram in words: quote request → server authorization, where required → cached flag lookup → established or new pricing calculation → decision log. The flag chooses a calculation. Your existing access checks determine who may request the quote.

Those are separate decisions.

Try Infrai for the server's boolean lookup when a plain REST API is enough: an HTTP-capable service can call it without installing a vendor SDK or maintaining its client-library version. Its public, unauthenticated discovery surface supplies request and response schemas and runnable examples. That self-describing contract gives the adapter author something concrete to validate before connecting a pricing decision to the lookup. These are integration advantages, not a claim of faster rollback.

One key also covers its backend modules. If the quote service already uses Infrai for another backend task, the flag adapter can use the same credential instead of adding another vendor key to the deployment. Keep that operational convenience separate from the rollback policy.

Use is_enabled for a boolean gate. Use get_value when the flag carries configuration, such as a plan limit or a UI variant. For the logistics rule here, define false as the established calculation and true as permission to use the new one. Browser-only flags are unsuitable for authorization or entitlement enforcement; keep those checks on the server.

The recovery trap is a cached true result. Retaining it after expiry because the next lookup is slow quietly extends the time during which new pricing can run. Here, an expired or failed lookup selects the established calculation. The trade-off is explicit: the new rule loses availability so the preferred rollback direction stays predictable. If established pricing is no longer commercially acceptable, that fallback is wrong; stop issuing quotes or choose another business-approved response.

## Pick the control plane and the recovery observer

LaunchDarkly is a serious candidate when you want a dedicated feature management product. Compare its documented integration behavior against your disable-to-observation requirement. An SDK can move integration work into a maintained client, while adding a dependency and lifecycle for your team to manage. Prefer that trade when the client does work you would otherwise own.

Unleash deserves a separate evaluation when deployment ownership matters. Read the deployment documentation alongside the SDK documentation, then assign responsibility for keeping decisions fresh. A deployment choice helps recovery only if somebody owns its operation.

ConfigCat is another dedicated alternative. Focus a trial on documented refresh behavior, defaults, and how application code receives a changed value. Choose it when that client model fits your recovery requirements better than an adapter you maintain. These are evaluation criteria, not a measured ranking of propagation speed.

A specialist is the better choice when its documented controls satisfy a governance or delivery requirement that the small middleware would otherwise need to implement. Infrai fits the narrower HTTP lookup job, with application-owned recovery policy. Don't turn that narrower recommendation into a claim that every feature-management workflow has the same needs.

The observer is a separate choice. Compare Grafana, Datadog, and Sentry for the recovery investigation rather than asking a flag boolean to explain an incident. Grafana is a candidate for the decision dashboard; Datadog is a candidate when an existing monitoring workflow should carry the recovery signals; Sentry is a candidate when exception investigation is the immediate job. Keep an established tool if it already supports the needed evidence. None of these roles replaces the pricing gate. Evaluate their documented integration requirements rather than assuming a flag check automatically supplies a dashboard, an alert, or an exception investigation.

## Build the pricing branch before connecting the control plane

The TypeScript service below runs a local Express quote endpoint. Install Express in a TypeScript-capable Node.js project, save the file as pricing.ts, and run it with your project's TypeScript runner. Add Express type declarations if the runner type-checks.

Its local flag fixture switches off after 10 seconds. That timer demonstrates a control-plane change; production should replace lookupFlag with a schema-validated server adapter. The 1-second cache and synthetic integer-cent amounts are illustrative choices, not measurements. Request /quote before and after the switch to observe the branch change.

```ts
import express from "express";

const app = express();
const ttlMs = 1_000;
let sourceEnabled = true;
let cached: { enabled: boolean; expiresAt: number } | undefined;
let pending: Promise<boolean> | undefined;

async function lookupFlag(): Promise<boolean> {
  return sourceEnabled;
}

async function enabledForQuote(): Promise<boolean> {
  if (cached && Date.now() < cached.expiresAt) return cached.enabled;
  if (pending) return pending;
  pending = (async () => {
    try {
      const enabled = await lookupFlag();
      cached = { enabled, expiresAt: Date.now() + ttlMs };
      return enabled;
    } catch (error) {
      cached = undefined;
      console.error(JSON.stringify({
        event: "pricing_flag_lookup_failed",
        fallback: "established",
        reason: error instanceof Error ? error.message : String(error),
      }));
      return false;
    } finally {
      pending = undefined;
    }
  })();
  return pending;
}

app.get("/quote", async (_req, res, next) => {
  try {
    res.locals.newPricing = await enabledForQuote();
    next();
  } catch (error) {
    next(error);
  }
}, (_req, res) => {
  const newPricing = res.locals.newPricing === true;
  const rule = newPricing ? "freight-v2" : "freight-v1";
  const quoteCents = newPricing ? 12_900 : 12_500;
  console.log(JSON.stringify({ event: "quote_priced", rule }));
  res.json({ currency: "USD", quoteCents, rule });
});

setTimeout(() => {
  sourceEnabled = false;
  console.log(JSON.stringify({ event: "demo_flag_disabled" }));
}, 10_000).unref();

app.listen(3000, () => console.log("Quote demo listening on port 3000"));
```

Concurrent requests share an in-flight lookup. Once a decision expires, the next request refreshes it; an idle service does not keep polling. The middleware also records the branch once per request, so the handler does not change pricing versions halfway through a quote. Preserve that property when you replace the fixture.

Before writing the adapter, inspect the real contract rather than guessing response fields. This standalone TypeScript script retrieves the public discovery manifest. It makes a real Infrai read, handles rate limits with bounded exponential backoff and Retry-After, and surfaces unsuccessful response bodies. Run it separately with the same TypeScript runner; it requires a Node.js runtime with fetch. No API key is required for this public discovery request.

```ts
async function inspectFlagContracts(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  for (let attempt = 0; attempt < 3; attempt += 1) {
    const response = await fetch("https://api.infrai.cc/v1/discovery", {
      method: "GET",
      headers: apiKey ? { Authorization: `Bearer ${apiKey}` } : {},
      signal: AbortSignal.timeout(5_000),
    });
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
      const retryMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1_000)
        : Number.isFinite(dateMs) ? Math.max(0, dateMs - Date.now()) : 0;
      const waitMs = Math.max(250 * 2 ** attempt, retryMs);
      const body = await response.text();
      if (waitMs > 5_000) {
        throw new Error(`Rate limit exceeds inspection budget: ${body}`);
      }
      await new Promise<void>((resolve) => setTimeout(resolve, waitMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Discovery ${response.status}: ${await response.text()}`);
    }
    const manifest: unknown = await response.json();
    console.log(JSON.stringify(manifest, null, 2));
    return;
  }
}

inspectFlagContracts().catch((error: unknown) => {
  console.error(error instanceof Error ? error.message : String(error));
  process.exitCode = 1;
});
```

Discovery inspection is not flag evaluation. Use the manifest's path field and the relevant capability schema to build and validate the production adapter. For authenticated reads, load the key from the server environment and send Bearer authorization with an explicit GET method. Bound the request with cancellation. Honor rate-limit backoff only within the quote's lookup budget; otherwise choose the approved fallback. Don't let retries turn a short middleware decision into an unbounded wait.

Keep the lookup read-only. If the surrounding workflow writes an accepted shipment, give that operation a durable idempotency contract. Retrying a flag read does not make a business write safe.

## How do you know the disable reached every instance?

Rehearse three events: a quote uses new pricing, an operator disables the flag, and requests continue across cache expiry. Inspect the rule field and decision logs. Then exercise a lookup that exceeds its deadline. Those are application acceptance checks, not claims about measured provider performance.

Watch the branch.

Count decisions by pricing-rule version and count lookup failures separately. A rising fallback count means something different from a deliberate disable. Record the requested rollback time and each instance's first observation of the disabled value. With polling, each process has its own freshness state; one successful observation cannot establish that every instance has switched. Route those signals into the monitoring system you selected and assign an operator to the recovery procedure.

Keep shipment addresses and customer details out of flag-decision logs unless they are necessary for the stated purpose. A rule name and outcome are a better starting point. The data minimization principle helps keep a recovery investigation from creating an unnecessary customer-data trail.

## Limits to put in the runbook

A polling design needs a freshness budget. Set the rollback objective first, then allocate time to refresh, lookup, and requests already in flight. The sample TTL illustrates only the application portion; it cannot establish a service-wide guarantee.

Use a change record for flag edits, monitoring for decision counts and alerts, and deployment controls for code recovery. Preserve the established pricing path until the new rule is accepted. When retiring a flag, keep naming and versioning conventions and review deletion carefully: deletion has no recycle bin.

A committed shipment needs a business compensation procedure. A boolean cannot undo that commitment.

If this boundary fits your service, start with the [server-side flag rollout guide](https://docs.infrai.cc/en/guides/flags/answers/nodejs-feature-flags-api-simple-rollout-percentage-user/) and validate the lookup contract before replacing the fixture.

## References

- [Martin Fowler, Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
- [LaunchDarkly documentation](https://launchdarkly.com/docs/)
- [Unleash documentation](https://docs.getunleash.io/)
- [ConfigCat SDK documentation](https://configcat.com/docs/sdk-reference/overview/)
- [Grafana documentation](https://grafana.com/docs/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Sentry documentation](https://docs.sentry.io/)
- [GDPR Article 5, data minimization](https://gdpr-info.eu/art-5-gdpr/)
- [Infrai capability sheet](https://docs.infrai.cc/llms.txt)
