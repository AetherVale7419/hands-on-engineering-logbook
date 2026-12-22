# Live Poll Presence: Choosing Batch Publish Versus Individual Updates During Play

A live game poll needs an honest denominator. If the dashboard shows votes against an old online-player count, fewer HTTP requests won't make that percentage useful. Short answer: batch publish when many poll values change together; use individual publish for sparse updates and immediate interactions. Keep presence observations distinct from vote totals, and measure the age of both.

For a Node.js publisher, fifty correlated updates can become one request. The trade-off is the accumulation window: batching adds that waiting time before publication. For example, a proposed 20 ms window deliberately permits up to 20 ms of accumulation delay; that is an illustrative budget, not measured service latency. Start with the interaction you can afford to delay. Chat should stay outside that window.

## What does an accurate presence count actually tell you?

Before: the dashboard says “18 votes, 30 online,” and the host reads that as a participation rate. After: the dashboard identifies which poll the votes belong to and when the online population was observed. The second display gives the host enough context to interpret the numbers. It still needs a defined denominator.

Count eligible players.

“Connected now,” “eligible when the poll opened,” and “has submitted a ballot” answer different questions. Choose one for the participation denominator. A player who leaves after voting makes those definitions diverge immediately. Batching cannot resolve that policy decision, and one HTTP request should not be presented as proof that every recipient has the same state. This matters especially if the host closes voting while players are reconnecting: a change in the displayed population must not silently change what a participation percentage means.

The diagram in words: game session → accepted ballots and presence observations → a small publication window for dashboard state → subscribed displays. Carry the poll identifier through the path. Preserve the distinction between accepting a ballot, observing a player, and publishing a display update.

Count accepted ballots at the application boundary. Track presence age separately. Record publication attempts and failures. A successful publisher request is useful evidence about the publisher; it is not an acknowledgment from every player.

## Should I batch publish many simultaneous realtime updates or use individual requests?

Use a small window for a burst of related scoreboard values. Publish a sparse change individually when there is little to combine. For the fifty-update example, the request count falls from fifty to one; that says nothing about measured delivery latency or how many players actually saw the result.

Infrai offers a plain REST API with no SDK to install, plus a single API key and unified billing for realtime and observability. Anything that can send an HTTP request can call it; the poll worker has no client library version to maintain. One key and one bill reduce credential setup and billing reconciliation across the live display and its instrumentation. This unified API spans 295 routes across 20 modules. Its public, self-describing discovery surface supplies request and response schemas without a key, so a poll worker's presence and publishing contracts can be inspected before wiring the display. That convenience concentrates trust in one provider, which belongs in the integration decision.

The following TypeScript example reads presence before reporting a publication plan. Set INFRAI_BASE_URL to the documented HTTPS API base ending in v1, INFRAI_API_KEY to your server-side key, and POLL_CHANNEL to an existing channel. Run it with a TypeScript runner in a Node.js environment with fetch. The example leaves the response untyped rather than assuming undocumented presence fields. Its vote records are illustrative application data, not a publish request schema.

```ts
type Update = { pollId: string; votes: number };

async function readPresence(channel: string): Promise<unknown> {
  const baseUrl = process.env.INFRAI_BASE_URL;
  const key = process.env.INFRAI_API_KEY;
  if (!baseUrl || !key) {
    throw new Error("Set INFRAI_BASE_URL to the API v1 base and INFRAI_API_KEY");
  }

  const url = new URL(
    baseUrl.replace(/\/$/, "") +
      "/realtime/presence/get/" + encodeURIComponent(channel),
  );
  for (let attempt = 0; attempt < 3; attempt++) {
    const response = await fetch(url, {
      method: "GET",
      headers: { Authorization: `Bearer ${key}` },
    });
    const body = await response.text();
    if (response.status === 429 && attempt < 2) {
      const retryAfter = response.headers.get("Retry-After");
      const seconds = retryAfter === null ? NaN : Number(retryAfter);
      const dateMs = retryAfter === null ? NaN : Date.parse(retryAfter);
      const serverDelayMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(dateMs) ? Math.max(0, dateMs - Date.now()) : 0;
      const delayMs = Math.max(serverDelayMs, 250 * 2 ** attempt);
      await new Promise((resolve) => setTimeout(resolve, delayMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(`Presence read returned ${response.status}: ${body}`);
    }
    return JSON.parse(body) as unknown;
  }
  throw new Error("Presence retry budget exhausted");
}

async function main(): Promise<void> {
  const channel = process.env.POLL_CHANNEL;
  if (!channel) throw new Error("Set POLL_CHANNEL to an existing game channel");
  const presence = await readPresence(channel);
  const observedAtMs = Date.now();
  const updates: Update[] = [
    { pollId: "arena-7", votes: 18 },
    { pollId: "arena-8", votes: 12 },
  ];
  const mode = updates.length > 1 ? "batch" : "individual";
  console.log(JSON.stringify({ presence, observedAtMs, mode, updates }, null, 2));
}

main().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

The output keeps the presence response alongside two illustrative poll totals and chooses batch mode because there are two updates. It performs no write. The timestamp records when this process obtained the response, not when the server last observed every player. Map the documented presence response to your eligibility policy before deriving a denominator. An accumulator still needs a deadline so a quiet poll cannot leave an update waiting forever.

Keep chat separate.

There is another trap. Combining replacement totals differs from dropping one of two vote increments. Keep accepted ballot events in the authoritative processing path. Combine display state only when its meaning permits it. The plan retains both input updates; it does not demonstrate an accumulator, an atomic batch, or recipient delivery.

## Observe the delay you deliberately introduced

Give the host dashboard two freshness indicators: age of the last tally observation and age of the last presence observation. A fresh tally beside an old population estimate deserves a different interpretation from two fresh observations.

Instrument the accumulator too. Record its oldest update age at flush, the number of updates in each planned publication, request duration, and the outcome of each attempt. Use a poll identifier to join logs, while keeping aggregate metrics bounded rather than creating a distinct metric series for every player. These are application instrumentation choices, not claims about a provider's metrics API. Keep the waiting interval and the request duration separate: a fast HTTP response can still follow an excessive wait in the accumulator.

Skip the green badge.

A useful alert asks whether presence age has exceeded the dashboard's declared freshness budget. Another asks whether the oldest queued publication has exceeded the intended window. Set those budgets from the game interaction and test under reconnects; an unexplained numerical threshold would be arbitrary.

The before/after is operationally useful: “publish succeeded” becomes “the request succeeded, the tally is this old, and the population observation is that old.” Now the host can tell what the dashboard actually knows.

## Compare presence contracts before choosing a service

Pusher Channels, Ably, and PubNub are real alternatives to evaluate for this poll. Compare integration boundaries rather than assigning an unsupported speed ranking. The table describes where to focus implementation and acceptance testing; setup effort depends on the application's existing code and identity model.

| Option | Integration approach | Setup work to budget | Suitable evaluation context | Main boundary to check |
| --- | --- | --- | --- | --- |
| Combined REST approach described above | HTTP requests; no required SDK | Inspect public schemas and map presence into the poll's eligibility rule | A backend that needs realtime and observability through one interface | Shared credentials simplify setup but concentrate trust; batching alone does not establish presence accuracy |
| Pusher Channels | Server publishing plus client channel integration | Wire channel subscriptions and presence authorization into game identity | A poll organized around session channels | Channel membership still needs an application definition of voting eligibility |
| Ably | Realtime client integration and REST publishing | Map application identity and exercise presence through reconnect | A poll where reconnect behavior is central to acceptance testing | Presence membership and accepted ballots answer different questions |
| PubNub | SDK or REST integration | Align user identity, channels, and presence observations | A poll where the relationship between players and presence observations needs explicit testing | A presence observation alone does not prove receipt of a poll result |

All three deserve a fair trial. Use the same poll script: open voting, accept ballots, disconnect a voter, reconnect that voter, then close the poll. Inspect the denominator at each transition and the evidence distinguishing request acceptance from recipient delivery. Choose the integration that preserves your meaning of presence. No service wins this test merely because it accepts a batch.

These are evaluation priorities, not measured differences in accuracy. If the existing game already has a working client integration, retaining it may avoid identity and subscription work that a new HTTP publishing interface does not remove.

## Why not batch everything or use presence as a delivery receipt?

The first objection is sensible: if one request can carry fifty updates, why keep individual publication? Because accumulation time is part of the interaction. A quiet session may produce only one change during the window. There is then no bundle to justify the wait. Chat and similarly immediate interactions deserve their own path, while correlated dashboard state can tolerate a deliberately small collection window.

The second objection is more subtle: if presence says a player is online, why worry about whether they saw the result? The observation and delivery attempt happen at different moments. Treat presence as an observation with an age, not a promise about the next send. After reconnect, reconcile the display against authoritative poll state. For any write retries, preserve a stable event identity and verify the selected operation's idempotency contract before retrying; a repeated attempt must not become another ballot.

Batch correlated display updates. Keep immediate interactions individual. For the live poll, make presence freshness and the denominator definition visible before celebrating the smaller request count.

## Sources

References for checking channel integration, presence contracts, and transport scope:

- Pusher Channels presence documentation: https://pusher.com/docs/channels/using_channels/presence-channels/
- Ably presence documentation: https://ably.com/docs/presence-occupancy/presence
- PubNub presence documentation: https://www.pubnub.com/docs/general/presence
- W3C WebRTC 1.0: https://www.w3.org/TR/webrtc/

WebRTC is a transport reference, not evidence of batch-publish semantics or a poll's eligibility policy.
