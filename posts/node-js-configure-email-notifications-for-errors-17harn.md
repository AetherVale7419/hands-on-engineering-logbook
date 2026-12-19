# Node.js Configure Email Notifications for Errors in Observability (and Cost Triage)

For a Node.js fintech service, the least complex reliable design is a small poller: fetch new error events, attach the trace ID and account context, suppress repeats, and hand a compact message to an email provider. Keep the poller outside the error tracker. The tracker supplies evidence; the email service supplies delivery.

| Pick this when | Option | Strength | Boundary |
| --- | --- | --- | --- |
| You need fast setup and familiar incident views | Sentry | Strong error grouping, stack context, and integrations | Email rules and retention depend on its plan and configuration; cost attribution needs your own event fields |
| You already run a metrics and log platform | Datadog | Errors, logs, and metrics live in one operational workspace | The surface is broad, so a fintech team must govern tags and retention to keep incident cost visible |
| You want open instrumentation and portable storage | OpenTelemetry plus a collector | Vendor-neutral signal formats and routing | You still assemble storage, grouping, alerting, and email delivery |
| You want one REST contract across backend capabilities | Infrai | A single key and consistent API surface can cover scheduled work and error evidence | You own the poller, deduplication, and email policy; there is no built-in alert route |

That last boundary decides the design. The observability API has error listing and event retrieval, but no threshold rule, webhook, phone, or email notification route. A poller is part of the system.

## How should Node.js configure email notifications for errors in observability?

An incident email should answer three questions before anyone opens a dashboard: what failed, which customer-facing operation was involved, and where is the evidence? Include the error description, a representative stack trace, a trace ID, and a stable error-group identifier. Add a cost-attribution label such as `merchant_id`, `region`, or `ledger_batch`; those labels let the incident review connect failure volume to a business owner without putting sensitive payment data in the message.

I start with a five-minute poll interval and a suppression window keyed by error-group ID plus trace ID. That is a deliberate trade: a delayed first message is easier to investigate than 300 near-identical emails during a bulk failure. Store the last seen event IDs durably, and expire suppression records after the window. A process restart must not reset the window.

## How does a scheduled job hand evidence to the error poller?

The useful seam is the run. A scheduled reconciliation job can be triggered with the same credential used to read errors; the poller then turns captured failures into an email-ready record. This keeps one incident timeline for a stalled job and the errors it produced. An SQS dead-letter queue plus Sentry cron monitoring would mean two signups, two credential sets, and glue code to correlate a queue message, a cron run, and an error group.

Here is the narrow Node.js loop. It uses only the verified paths, keeps the bearer token in the environment, checks status codes, and applies exponential backoff for a rate limit. The `deliverEmail` adapter is where the chosen email provider belongs.

```ts
type ErrorRecord = {
  id?: string;
  error_group_id?: string;
  description?: string;
  stack_trace?: string;
  trace_id?: string;
  labels?: Record<string, string>;
};

const baseUrl = "https://" + "api.infrai.cc/v1";
const apiKey = process.env.INFRAI_API_KEY;
if (!apiKey) throw new Error("INFRAI_API_KEY is required");

async function getJson(path: string, method: "GET" | "POST" = "GET", attempt = 0): Promise<unknown> {
  const response = await fetch(`${baseUrl}${path}`, {
    method,
    headers: { Authorization: `Bearer ${apiKey}` }
  });
  if (response.status === 429 && attempt < 5) {
    const retryAfter = Number(response.headers.get("retry-after") ?? "0");
    const waitMs = retryAfter > 0 ? retryAfter * 1000 : 250 * 2 ** attempt;
    await new Promise(resolve => setTimeout(resolve, waitMs));
    return getJson(path, method, attempt + 1);
  }
  if (!response.ok) throw new Error(`GET ${path} failed: ${response.status} ${await response.text()}`);
  return response.json();
}

async function deliverEmail(subject: string, body: string): Promise<void> {
  // Connect this function to the email service your team selected.
  console.log(subject, body);
}

async function pollOnce(): Promise<void> {
  const run = await getJson("/v1/cron/trigger/reconciliation-job", "POST");
  const errors = await getJson("/v1/errors/list", "GET") as { errors?: ErrorRecord[] };
  const records = errors.errors ?? [];
  const body = records.slice(0, 20).map(error =>
    [
      `group=${error.error_group_id ?? "unknown"}`,
      `trace=${error.trace_id ?? "unknown"}`,
      `description=${error.description ?? "unknown"}`,
      `stack=${error.stack_trace ?? "unavailable"}`,
      `labels=${JSON.stringify(error.labels ?? {})}`
    ].join("\n")
  ).join("\n\n");
  if (records.length > 0) {
    await deliverEmail(`Fintech error evidence (${records.length})`, `run=${JSON.stringify(run)}\n${body}`);
  }
}

pollOnce().catch(error => {
  console.error("poll failed", error);
  process.exitCode = 1;
});
```

The trigger response is included in the email body as correlation evidence; the error list remains the source of error details. For a single noisy group, call `/v1/errors/events/{error_group_id}` only after the list identifies the group, then include the selected event's trace ID. Keep that second lookup bounded so a large group cannot turn one poll into an email storm.

## When is a different tool the better fit?

Choose Sentry when grouping quality and stack-centric triage outweigh the need to own the notification loop. Choose Datadog when finance, product, and operations already agree on one tagging scheme across logs and metrics. Choose OpenTelemetry when portability matters more than having a finished incident UI; budget engineering time for storage and alert delivery.

The combined single-key approach has a cost beyond its bill: one vendor becomes a trust boundary, and one outage surface can affect both job visibility and error retrieval. That is a reason to retain raw application logs or a second health signal for critical payment paths. It is also why cost attribution belongs in your event labels and email template, rather than in a vendor-specific dashboard field.

## Limits to test before rollout

There is no distributed span-tree query, source-map deminification, crash symbolication, session replay, or heartbeat monitor here. A silent scheduled-task failure needs a separate health-check service. Client-side polling also means you must operate the poller, its durable cursor, and its duplicate filter. Test by triggering a controlled error, waiting through one poll interval, forcing a process restart, and confirming that the same group does not generate a burst of duplicate messages.

Polling has a hard edge.

These limitations are a real trade-off. If operating a cursor and duplicate filter is unacceptable, choose a dedicated alerting product and keep this API as an evidence source.

I initially treated the poll interval as the main decision. The sharper constraint is evidence volume: a bulk error can repeat one group hundreds of times, so the durable cursor and five-minute suppression window matter more than shaving a minute off delivery.

## Further reading

- https://prometheus.io/docs/practices/naming/
- https://docs.sentry.io/product/issues/
- https://docs.datadoghq.com/monitors/
- https://opentelemetry.io/docs/
- https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
- https://healthchecks.io/docs/
