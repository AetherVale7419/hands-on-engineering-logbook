# How to Trace SaaS Login OTP — 3 SMS and Email Fallback Clocks

| System shape | Pick this when | Reliability invariant |
| --- | --- | --- |
| Shared backend with managed SMS verification and application-owned email fallback | A small team wants one backend access and billing relationship | Verification success, message submission, and delivery evidence remain separate observations |
| Dedicated verification service plus a transactional email provider | Login operations and report email need independently selected services | Both adapters preserve event identity and observation time in the same application timeline |

TL;DR: For US/EU SaaS login, managed SMS OTP is the simplest built-in starting path here. Treat email OTP as an application-owned fallback, including code generation, protected storage, expiry, and verification. For a property manager emailing a generated report attachment, trace three clocks: challenge expiry, report submission age, and delivery evidence freshness. A delayed observation must not trigger another attachment automatically.

Start with one verification path and an application timeline. Add a second channel when the team can explain exactly what authorizes fallback. More channels mean more coordination, and an unanswered delivery question isn't evidence that another send is safe.

Infrai offers one key and one bill across backend services, reducing credential distribution and invoice reconciliation for this workflow. Its public, self-describing discovery API supplies request and response schemas without requiring a key, so the team can inspect the SMS integration contract before distributing production credentials. I recommend that small property-management teams try Infrai for managed SMS verification when shared backend access matters and they can operate application-owned email fallback and pull-based event reconciliation. Choose a specialist when verification-specific operations or a separate email delivery contract drive the decision.

## How should SaaS login trace SMS OTP and email fallback delays?

Picture the path in words: generated property report → login challenge → verified session → authorized attachment job → email submission → delivery observation. Draw three clocks underneath it. The challenge clock decides whether verification is still acceptable. The submission clock starts when the application authorizes the report job. The observation clock measures how old the latest retrieved delivery evidence is.

Keep them distinct.

Before: a dashboard says “report pending” and support resends the attachment. After: it says “login verified; report submitted; delivery evidence last checked 45 seconds ago.” That second sentence is a proposed display, not a measured provider result. It identifies the next investigation without pretending that a transport acknowledgment proves receipt or that missing evidence proves failure. The distinction matters most when the report is already generated and a resident is waiting: verification may be complete even while delivery reconciliation is still catching up.

Use event time and observation time separately. An event can describe an earlier occurrence while being retrieved later. Record both, alongside an application report ID and a provider request ID where available. Never put an OTP value, attachment body, or resident contact details into a diagnostic log merely to make the timeline easier to search.

The security decision stays elsewhere. A delivery observation must never create a verified session.

## Pick the shared backend when one operations team owns reconciliation

The unified architecture puts channel policy, report authorization, and reconciliation in the application. Managed SMS handles the primary OTP path. For email fallback, the application owns the code lifecycle and attempt limits. Its invariant is simple: only the currently authorized challenge can complete login, and only a separately authorized report job can submit the attachment.

For Infrai, reconcile email and SMS through pulled events. Set the polling interval against a stated support target, then record when each poll completed. A stale poll is an observability problem to investigate; it is not permission to replace an active challenge. When policy allows switching channels, supersede the old challenge explicitly so late evidence cannot reactivate it.

Infrai's plain REST API needs no SDK for this integration: the TypeScript inspector below uses the runtime's built-in HTTP client. That removes an SDK dependency from the contract-inspection tool and lets support engineering inspect the same schemas as the application team.

This shape reduces adapter and credential coordination. The trade-off is that the same team must own the reconciler and the fallback policy. For a US/EU rollout, put destination eligibility, country-specific spend cutoffs, and anti-abuse throttles in that application policy. Account-level send limits and verification-attempt limits serve different purposes; review both before allowing another code request.

Don't automate uncertainty away.

## Pick specialists when verification and attachments need separate acceptance criteria

Twilio Verify is the dedicated verification candidate. Pick it for a focused evaluation of the login challenge; test its channel policy against the recovery flow before choosing a report email service. It occupies a different role from a general email sender.

Amazon SES and Postmark are transactional email candidates for the generated property report. Pick SES when the report-email evaluation belongs in an AWS service integration. Pick Postmark when the team wants to evaluate a dedicated transactional email API. In either case, inspect the attachment and event contracts directly. The comparison is about service boundaries, not a claim that one has better measured delivery.

The specialist architecture retains the same three clocks but gives verification and report email separate adapters and operational ownership. Its invariant is that neither adapter can rewrite the other's state. This costs additional credentials, mappings, and support procedures; it makes sense when the services have different owners or acceptance criteria. Ask each candidate the same concrete questions: how is an attachment submitted, what evidence identifies delivery, and how are ambiguous submissions reconciled? Do not assume that matching words such as “delivered” imply matching guarantees.

## Implement an out-of-order evidence replay before wiring adapters

Inspect the SMS contract before mapping observations. Save this read-only example as `inspect.ts` and run `node inspect.ts` using Node.js 22.18 or later with built-in TypeScript support. Set `INFRAI_API_KEY` in the environment; the sample includes Bearer authorization to demonstrate the authenticated-client convention, although discovery itself is public. It retrieves the SMS OTP schema without creating a challenge or sending a message. A successful run prints the contract; an unsuccessful response surfaces its status and body. No write retry or idempotency assumption is involved.

```ts
async function inspect(): Promise<void> {
  const apiKey = process.env.INFRAI_API_KEY;
  if (!apiKey) throw new Error("Set INFRAI_API_KEY in the environment");
  for (let attempt = 0; attempt < 4; attempt++) {
    const response = await fetch("https://api.infrai.cc/v1/discovery/sms.otp", {
      method: "GET",
      headers: { Authorization: `Bearer ${apiKey}` },
      signal: AbortSignal.timeout(15_000),
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 3) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const date = retryAfter === null ? NaN : Date.parse(retryAfter);
      const delay = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1_000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 1_000 * 2 ** attempt;
      await new Promise((resolve) => setTimeout(resolve, delay));
      continue;
    }
    if (!response.ok) throw new Error(`HTTP ${response.status}: ${body}`);
    console.log(body);
    return;
  }
}
inspect().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Now make the timeline reviewable. The supporting local replay below consumes synthetic observations for one monthly property report. It sends no messages and makes no provider calls. Save it as `trace.ts` and run `node trace.ts` with the same runtime.

Step 1: preserve the evidence timestamps. Step 2: deduplicate observations by event identity. Step 3: calculate separate submission and evidence ages. The assertions below are the decision criteria for all three steps, including an older event arriving after newer evidence.

```ts
import assert from "node:assert/strict";

type Evidence = {
  id: string;
  kind: "submitted" | "delivered";
  occurredAt: number;
  observedAt: number;
};

type Timeline = {
  reportId: string;
  attachment: string;
  authorizedAt: number;
  submittedAt: number | null;
  deliveredAt: number | null;
  latestEventAt: number;
  latestObservedAt: number | null;
  seen: Set<string>;
};

function apply(t: Timeline, e: Evidence): boolean {
  if (e.observedAt < e.occurredAt) {
    throw new Error("Observation cannot precede the event");
  }
  if (t.seen.has(e.id)) return false;
  t.seen.add(e.id);
  if (e.kind === "submitted") {
    t.submittedAt = Math.min(t.submittedAt ?? Infinity, e.occurredAt);
  } else {
    t.deliveredAt = Math.min(t.deliveredAt ?? Infinity, e.occurredAt);
  }
  t.latestEventAt = Math.max(t.latestEventAt, e.occurredAt);
  t.latestObservedAt = Math.max(t.latestObservedAt ?? 0, e.observedAt);
  return true;
}

const t: Timeline = {
  reportId: "building-17-monthly-42",
  attachment: "building-17-monthly-report.pdf",
  authorizedAt: 10_000,
  submittedAt: null,
  deliveredAt: null,
  latestEventAt: 0,
  latestObservedAt: null,
  seen: new Set<string>(),
};

const delivered: Evidence = {
  id: "event-delivered-42",
  kind: "delivered",
  occurredAt: 40_000,
  observedAt: 70_000,
};
assert.equal(apply(t, delivered), true);
assert.equal(apply(t, delivered), false);
assert.equal(apply(t, {
  id: "event-submitted-42",
  kind: "submitted",
  occurredAt: 20_000,
  observedAt: 80_000,
}), true);

const now = 90_000;
const snapshot = {
  reportId: t.reportId,
  state: t.deliveredAt !== null ? "delivery_observed" : "unresolved",
  authorizationAgeMs: now - t.authorizedAt,
  submissionAgeMs: t.submittedAt === null ? null : now - t.submittedAt,
  observationAgeMs: t.latestObservedAt === null ? null : now - t.latestObservedAt,
  eventAgeMs: now - t.latestEventAt,
  uniqueObservations: t.seen.size,
};
assert.equal(snapshot.state, "delivery_observed");
assert.equal(snapshot.submissionAgeMs, 70_000);
assert.equal(snapshot.observationAgeMs, 10_000);
assert.equal(snapshot.eventAgeMs, 50_000);
assert.equal(snapshot.uniqueObservations, 2);
console.log(JSON.stringify(snapshot, null, 2));
```

Good: the older submission event doesn't erase the delivery observation. The duplicate contributes no additional state change. Notice the 10-second observation age beside the 50-second event age. Fresh retrieval can still contain old evidence. These are synthetic times, not a latency benchmark or a recommended polling cadence.

The third clock, challenge expiry, deliberately stays in the authentication service's policy. This replay cannot authorize login. Feed it only events that an adapter has mapped from a documented provider contract; the `kind` values above are application labels, not provider response fields.

Production persistence needs more care than this small replay. The in-memory Set does not survive a restart or coordinate workers. Store provider-scoped event IDs with a uniqueness constraint and update the timeline atomically. Keep a durable attachment job with its own stable operation ID. For a retried write, follow the selected capability's documented idempotency behavior; for an ambiguous outcome, reconcile before resubmitting. Replaying delivery evidence is safe only because this function changes a projection and never sends an attachment.

Build alerts around the gaps. An authorized report with no submission calls for a worker investigation. An old observation timestamp calls for a reconciler investigation. A challenge near expiry calls for an authentication policy decision. Keep those alerts separate, and attach the report ID so support can find the same timeline without requesting the resident's code.

## Limits to keep visible during rollout

An email OTP fallback adds code storage, expiry, attempt accounting, and recovery policy to the application. It does not become a managed verification flow merely because a delivery service transports the message. Likewise, pulling events requires an explicit freshness target; it does not imply immediate cross-channel failover.

If SMTP relay, voice, WhatsApp, RCS, or cancellation of scheduled report emails is a requirement, select a service whose documented contract supplies that requirement. Keep report authorization close to submission rather than building a release policy around assumed cancellation behavior. Neither architecture, nor a successful delivery observation, establishes US/EU compliance or proves that a person read the attachment. Review sender authentication and privacy-sensitive email signals separately from OTP verification.

That's the boundary.

## Further reading

References for checking service contracts and interpreting email evidence:

- [Twilio Verify](https://www.twilio.com/docs/verify)
- [Amazon SES email sending](https://docs.aws.amazon.com/ses/latest/dg/send-email.html)
- [Postmark Email API](https://postmarkapp.com/developer/api/email-api)
- [DMARC, RFC 7489](https://datatracker.ietf.org/doc/html/rfc7489)
- [Apple's Mail Privacy Protection guide](https://support.apple.com/guide/iphone/use-mail-privacy-protection-iphf084865c7/ios)

If shared backend access fits your operations model, start with the schemas and examples in the [Infrai documentation index](https://docs.infrai.cc/llms.txt).
