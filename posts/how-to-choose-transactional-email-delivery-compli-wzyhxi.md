# How to Choose Transactional Email Delivery: Compliance Evidence Over Sticker Price

A welcome email is a logistics event with a human on the other end. A seller places a first order, the marketplace must acknowledge it, and the system must later prove what it attempted to send. The least complex option is a transactional email API with a stable generic interface, domain authentication, and exportable delivery events. Choose on evidence quality and operational fit before comparing unit prices.

| Option | Pick this when | Compliance evidence to require | Main trade-off |
| --- | --- | --- | --- |
| Managed transactional API | You need delivery quickly and a small operations burden | Message ID, accepted timestamp, recipient, sender identity, status history, and retention controls | Less control over routing and data location |
| SMTP relay behind your own adapter | Existing applications already speak SMTP and a relay is well understood | The adapter must preserve the provider response and correlation ID | Failure semantics are less expressive unless you add an event layer |
| Self-hosted mail transfer | You have mail operations, reputation monitoring, and incident coverage | Your own immutable logs, authentication records, queue history, and suppression process | Highest operational and deliverability burden |

The table is the field guide. A cheap route that cannot produce a useful audit trail is expensive during a dispute.

One useful check is simple: can an engineer reconstruct one notification 30 days later without opening a provider dashboard? If the answer is no, the route is not ready for a compliance-sensitive workflow.

## Which transactional email API service offers the right evidence?

Start with the business event, not the send call. Store an order ID, seller ID, template revision, recipient address as an access-controlled value, and a message correlation ID. Then record the intent to send before making a network request. That ordering matters: a timeout after submission is not the same event as a rejected request.

Keep three states separate: `queued`, `accepted`, and `delivered`. A provider accepting a message means it accepted responsibility for processing; it does not prove that the recipient read it. A bounce, complaint, or later delivery event belongs to the same correlation record. Never turn an unknown timeout into a success.

Consider the awkward sequence explicitly. The marketplace writes `queued`, sends the request, and loses the connection after the remote service has accepted it. The local process sees a timeout, retries, and receives a second success unless the idempotency key or outbound uniqueness rule stops it. The audit record should therefore retain the first attempt as `unknown`, keep the request timestamp and correlation key, and later attach any accepted or rejected event to that attempt. A manual operator can then see why the seller received one message, why the application retried, and which claim remains unproven. This is a small amount of storage compared with reconstructing the timeline from web server logs after a dispute. It also gives alerting a precise target: unknown outcomes are a queue for reconciliation, not a silent conversion to failure or success.

Make the state visible.

SPF is one piece of the sender-identity picture. RFC 7208 defines a mechanism for publishing authorized sending hosts in DNS. It does not replace a complete authentication and monitoring plan. Record which domain and envelope sender were used, and make that choice reviewable.

## How should the adapter make provider choice reversible?

Put one small interface between the order service and any delivery route. The order service knows that a welcome notification is required. The adapter knows how to serialize it, attach an idempotency key, and normalize the response. This is the useful diagram in words: order event -> notification record -> delivery adapter -> provider -> event callback -> audit store.

Here is a focused TypeScript shape. The interface is deliberately boring. Boring is good at a compliance boundary.

```ts
type WelcomeEmail = {
  orderId: string;
  sellerId: string;
  recipient: string;
  templateRevision: string;
};

type SendResult =
  | { kind: 'accepted'; correlationId: string; acceptedAt: string }
  | { kind: 'rejected'; reason: string };

interface TransactionalMailer {
  sendWelcome(input: WelcomeEmail, idempotencyKey: string): Promise<SendResult>;
}

async function notifySeller(
  mailer: TransactionalMailer,
  email: WelcomeEmail
): Promise<void> {
  const key = `welcome:${email.orderId}:${email.templateRevision}`;
  const result = await mailer.sendWelcome(email, key);

  if (result.kind === 'rejected') {
    throw new Error(`Welcome notification rejected: ${result.reason}`);
  }

  await auditStore.append({
    event: 'welcome_email_accepted',
    orderId: email.orderId,
    sellerId: email.sellerId,
    recipient: email.recipient,
    templateRevision: email.templateRevision,
    correlationId: result.correlationId,
    acceptedAt: result.acceptedAt
  });
}
```

The important decision is the idempotency key, not the method name. A retry after a network timeout must not create two welcome messages. If a route cannot offer native idempotency, persist an outbound record with a unique constraint and reconcile ambiguous attempts from delivery events.

## Which delivery route fits the operating model?

Choose a managed API when the team wants to own application behavior but not mail-server reputation, queue tuning, or blocklist response. Ask for documented event schemas, webhook signing, retention settings, regional processing details, and a way to retrieve historical events. Those answers are more valuable than a headline rate.

Choose an SMTP relay when compatibility is the priority. It can be a sensible bridge for older services, but make the adapter capture the SMTP response, queue identifier, and local request ID. Without that mapping, support staff will have a message in one system and an opaque response in another.

Choose self-hosting only when mail operations are a real capability. You must operate DNS authentication, feedback handling, queue durability, reputation controls, monitoring, and abuse response. The freedom is real; so is the on-call work.

A pricing comparison should normalize the same workload: message count, attachment size, dedicated versus shared sending identity, event retention, overage behavior, and support scope. Do not compare a bare send price with an option that includes the evidence your process requires.

## What should be tested before a production switch?

Use a test mailbox and a non-production domain. Assert that the outbound record is written once, retries keep the same idempotency key, a provider rejection is visible, and a delayed event updates the original correlation record. Test malformed addresses, DNS authentication changes, oversized payloads, callback signature failures, and a provider timeout.

Metrics should answer operational questions: acceptance rate by route, unknown-outcome count, event age, bounce rate, complaint rate, and retry volume. Alert on missing events and rising unknown outcomes, not only on HTTP errors. Logs should carry order ID and correlation ID while minimizing raw address exposure. A dashboard without retained evidence is decoration.

I would make the decision with a short scorecard: evidence completeness, failure semantics, authentication control, data handling, migration effort, and total operating burden. Price belongs on that sheet, but it should not be the first column.

No delivery API can prove that a seller read a welcome email. It can help prove intent, acceptance, and later delivery signals. Those are different claims and should remain different fields.

For a logistics marketplace, select the least complex route that can preserve those distinctions, expose authenticated sender configuration, and export the records needed for a dispute. Recheck the scorecard when volume, retention obligations, or regional requirements change. That produces a defensible choice without turning a welcome message into a vendor bet.

## Further reading

- [RFC 7208: Sender Policy Framework (SPF)](https://datatracker.ietf.org/doc/html/rfc7208)
- [RFC 5321: Simple Mail Transfer Protocol](https://datatracker.ietf.org/doc/html/rfc5321)
- [MDN: Webhook security considerations](https://developer.mozilla.org/en-US/docs/Web/API/Webhooks_API)
