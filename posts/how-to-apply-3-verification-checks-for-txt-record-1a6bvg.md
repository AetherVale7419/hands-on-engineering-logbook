# How to Apply 3 Verification Checks for TXT Records and Zone Hygiene

Cached DNS answers put a limit on how quickly a store can move company mail. A fresh answer from one resolver does not establish that every sender has stopped using an older answer. TL;DR: separate third-party TXT verification from mail routing, preserve unrelated entries, and make the MX cutover depend on three explicit evidence checks. Choose a slower transition when the evidence is incomplete.

The useful question is which service still depends on each verification string, and what evidence permits a change without disturbing mail. Treat the migration as an observability exercise: record what changed, what was observed, and what remains unknown.

## 1. Separate verification evidence from routing intent

Before: a zone contains company-mail MX records, service-verification TXT values, and mail-policy TXT values, and someone calls all of them “the email settings.” After: each proposed edit has an owner, a purpose, and an explicit scope. That distinction is the first check. A verification token and a mail policy may both use TXT, but matching their record type does not establish that they have the same lifecycle.

Keep them separate.

Diagram in words: approved change plan → exact record comparison → resolver observations → mail acceptance evidence → cutover decision. Each arrow needs evidence. An unanswered question at one stage should remain visible at the next stage instead of disappearing into a green status badge.

DMARC supplies a concrete reason to be precise. Its policy discovery uses a TXT record at the domain's `_dmarc` name. That policy participates in mail authentication; it is not an expendable ownership-verification token. SPF is another TXT-based mechanism with its own rules. RFC 7208 prohibits multiple SPF records for the same owner name, so “preserve every TXT value and append another policy” is not a safe universal rule either. Classify the intended change before choosing whether to retain, replace, or remove a value.

For a hypothetical store at `shop.example`, the migration plan moves the approved MX set and retains unrelated verification and policy records. These names and the token below are illustrative data, not production configuration. Obtain actual mail destinations and verification values from the receiving service's instructions.

## 2. Compare exact records before approving the edit

The second check is a comparison against the planned result. DNS identifies records by more than their type. A comparison that groups everything under “TXT” can hide the removal of one service's verification string while retaining another service's string at the same name. Conversely, an MX-only change should not need a wholesale TXT rewrite.

The following TypeScript example is a local plan guard. Run it with a TypeScript runner or compile it with a TypeScript compiler. It makes no network requests and changes no DNS records. It uses normalized planning objects, not raw zone-file text: names are lowercase, fully qualified, and end in a dot; TXT data is represented as the logical value rather than its presentation-format quoting. The exact MX destination remains an explicit required input.

```ts
type Entry = {
  name: string;
  type: "MX" | "TXT";
  data: string;
};

const domain = "shop.example.";
const before: Entry[] = [
  { name: domain, type: "TXT", data: "service-proof=sample-token" },
  { name: domain, type: "MX", data: "10 previous-mail.example." },
];

// Supply this from the approved migration plan.
const approvedMx: Entry[] = [];

function key(entry: Entry): string {
  return JSON.stringify([entry.name, entry.type, entry.data]);
}

function checkPlan(
  current: Entry[],
  candidate: Entry[],
  approved: Entry[],
): void {
  if (approved.length === 0) {
    throw new Error("Missing approved MX destination; keep the plan blocked");
  }
  if (approved.some((r) => r.type !== "MX" || r.name !== domain)) {
    throw new Error("Approved records must be MX records for the store domain");
  }

  const expected = [
    ...current.filter((r) => !(r.name === domain && r.type === "MX")),
    ...approved,
  ];
  const expectedKeys = [...new Set(expected.map(key))].sort();
  const candidateKeys = [...new Set(candidate.map(key))].sort();
  if (JSON.stringify(expectedKeys) !== JSON.stringify(candidateKeys)) {
    throw new Error("Candidate differs from the approved MX-only change");
  }
}

const candidate = [
  ...before.filter((r) => !(r.name === domain && r.type === "MX")),
  ...approvedMx,
];

try {
  checkPlan(before, candidate, approvedMx);
  console.log(JSON.stringify({ stage: "plan", status: "pass" }));
} catch (error) {
  console.error(JSON.stringify({
    stage: "plan",
    status: "blocked",
    reason: error instanceof Error ? error.message : String(error),
  }));
}
```

Run it unchanged first. The expected result is `blocked`, with a missing-destination reason. This is deliberate: the example cannot invent the receiving provider's MX targets. Populate `approvedMx` with the approved targets and preferences, then rerun; the constructed candidate should pass. Remove the verification entry from `candidate` and rerun to confirm that the guard blocks an unrelated deletion. That last check catches the zone-hygiene mistake this example is built to prevent.

A passing result establishes only that the candidate matches this narrow plan.

The example does not validate provider configuration, TTLs, DNSSEC, or a complete exported zone. Include all protected records in a real comparison and adapt the representation to the DNS system's record format. Review TTL changes separately; they are absent from this small model.

## 3. What evidence makes the mail cutover ready?

The third check joins DNS observations to mail acceptance. Keep those signals distinct. RFC 1035 defines TTL as the interval for which a resource record may be cached; changing an authoritative answer does not retract an answer already cached elsewhere. Lowering a TTL shortly before switching MX therefore does not erase the lifetime of an older cached answer. Plan the preparation interval around the previous TTL, and record the time of each change. For example, a hypothetical previous TTL of 3600 seconds represents a one-hour cache lifetime; setting a shorter TTL at cutover doesn't make an existing cached answer expire immediately. For each observation, log the queried name, record type, resolver, timestamp, returned values, and outcome. Retain the approved plan alongside those observations. A useful dashboard can then distinguish an unexpected MX destination from an ordinary mixture of old and new answers during the planned transition. Avoid placing verification-token values in broad application logs; a stable internal record identifier is enough to correlate the change review.

Watch both signals.

Then test delivery to a controlled company mailbox and inspect the receiving system's acceptance evidence. RFC 5321 describes SMTP routing through MX records, including the preference values used when selecting destinations. A successful DNS lookup proves a lookup succeeded. It does not prove that the receiving mail system accepts the intended recipient, or that every external sender now sees the same routing information. Define which acceptance evidence the mail owner must approve before starting.

Use three separate statuses: plan comparison, DNS observation, and mail acceptance. Alert on an unexpected destination or a failed acceptance check. Keep an unresolved observation unresolved. A single aggregate success counter makes it too easy to mistake a healthy lookup for a completed migration.

## Can third party verification TXT records wait until after cutover?

Yes, if “later” means a separately owned review with evidence.

Keeping an unrelated verification TXT value during an MX cutover reduces the number of simultaneous edits. The trade-off is that the zone still needs lifecycle review afterward. Assign that review rather than treating retained records as permanent by default.

Do not infer that a token is disposable because initial verification succeeded. The service's documented verification lifecycle and its current dependency determine whether removal is appropriate. If those are unknown, the uncertainty is a reason to defer deletion. A successful mail test cannot answer a question about a different service's ownership check.

A faster cutover also requires accepting a period in which observers may see different cached answers. Where the migration arrangement permits it, retain the previous receiving path through the planned transition and inspect both receiving systems. If the old path cannot remain available, make that constraint part of the go/no-go decision before editing MX. No dashboard can shorten an already cached TTL.

## Why not delete every entry without a known owner?

An unknown owner is a review problem.

It isn't proof of an unused record. Export the relevant records, identify the service dependency, and obtain a removal decision before adding deletion to the change plan. DMARC and SPF deserve particular care because their TXT representation can make them look superficially similar to third-party verification values.

The operational overhead is real: someone must maintain the inventory, review the diff, and correlate DNS observations with mail evidence. Keep the tooling small enough that the mail owner can understand why a change is blocked. Begin with the three checks above. Expand automation when it makes a specific decision easier to audit.

For the store, the finish line is clear: the approved MX plan is present, observed answers are understood, the intended mailbox accepts mail, and unrelated service records remain accounted for. Record the evidence before closing the migration.

## References

RFC 1035 supports the DNS record and caching discussion. RFC 5321 supplies the SMTP routing model. RFC 7208 establishes the SPF record constraint. RFC 7489 describes DMARC policy discovery. The three-check workflow and local guard are operational recommendations, not additional protocol requirements.

## Sources

- RFC 1035 — Domain names implementation and specification: https://datatracker.ietf.org/doc/html/rfc1035
- RFC 5321 — Simple Mail Transfer Protocol: https://datatracker.ietf.org/doc/html/rfc5321
- RFC 7208 — Sender Policy Framework: https://datatracker.ietf.org/doc/html/rfc7208
- RFC 7489 — Domain-based Message Authentication, Reporting, and Conformance: https://datatracker.ietf.org/doc/html/rfc7489
