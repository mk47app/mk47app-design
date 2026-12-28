---
contract-version: "3"
skill: resolve-solution
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-design
role: tech-lead
lane: solution
act: decide
actor: claude-code
actor-type: agent
model: claude-opus-5-6
on-behalf-of: kmanoj845
---

# Decisions — solution

- status: awaiting-owner
- cycle: 1
- checked-at: 2026-12-28T11:36:46Z

## Q1 — Does mk47app-console change? · round 1, 1 of 4

- question: Is mk47app-console in, as the place where the local operator records an offer (requirement REQ-01, a complete offer is recorded)?
- scenario: The local operator states an offer part by part, and the signed PRD (product requirements document) names no app for it. Someone acting put mk47app-console in. No repo holds product code that could show it, so the choice is yours.
- example: The local operator records offers in mk47app-console; mk47app-shopper and mk47app-web do not change for this item.
- recommendation: A — The catalogue names the console as the operator's app, and the other two are described for shoppers, who see nothing in this item. No operator has been interviewed about the device they use, which the solution carries as an accepted risk.
- rests-on: the catalogue describes mk47app-console as the operator and admin web console [observed: mk47app-meta/.prayog/service-catalog-mk47app.yaml]; the operator can record offers in a web console where they work [assumed: ASM-16]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | in. The operator records the offer in mk47app-console. | Matches the vision's launch order and the catalogue: the operator and admin web console. | A web console may be awkward for an operator working at a shop from a phone. |
| **B** | out. The operator records the offer in mk47app-shopper, which becomes in instead. | A phone app suits work done at the shop. | The catalogue gives that app to shoppers, so one app would serve two roles; the impact map and the solution are redone. |
| **C** | out. The operator records the offer in mk47app-web, which becomes in instead. | The installable web app works on a phone without an Android build. | The catalogue gives that site to shopper-facing pages; the impact map and the solution are redone. |

- raiser: tech-lead
- blocks: true
- kind: impact
- answer: 
- round: 1
- applies-to: 1
- targets: PDC-05
- from: impact-questions Q1
- provisional: A. mk47app-console is in: the local operator records offers there. mk47app-shopper and mk47app-web are not where the operator records an offer, and this answer gives neither a reason to change for this item. Source: mk47app-meta/product-foundation/vision.md line 47 (launch order: internal web console for the local operator and platform admin); the service catalogue agrees. Limit: no source says on what device the operator records offers and no operator has been interviewed, so treat that as an assumption. This does not decide mk47app-api.

## Q2 — Does mk47app-api change? · round 1, 2 of 4

- question: Is mk47app-api in, as the place where a recorded offer is kept, with the agreement confirmation, who recorded it and when?
- scenario: The operator records offers in mk47app-console, and the signed PRD (product requirements document) leaves which services hold the record to the impact map. Someone acting put mk47app-api in. No source names it as the home of offers, so the choice is yours.
- example: mk47app-api keeps each offer with its agreement confirmation, who and when; mk47app-console records it by calling mk47app-api.
- recommendation: A — The catalogue makes mk47app-api the backend for coupon claim and redemption, which the PRD says come next and need the offer. Keeping offers in the console would have to be undone then.
- rests-on: the catalogue describes mk47app-api as the backend, naming coupon claim and redemption but not offers [observed: mk47app-meta/.prayog/service-catalog-mk47app.yaml]; showing the offer, claiming a coupon and redemption come next [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § intent]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | in. mk47app-api checks and keeps the offer, and mk47app-console calls it. | One backend holds the offers that later items will show, claim and redeem. | Two repos change with a call between them, and a lost reply can leave an offer recorded that the operator was told was not. |
| **B** | out. mk47app-console checks and keeps the offer itself, and mk47app-api does not change. | One repo changes and there is no call to agree between services. | The offers sit behind the operator console, so shopper surfaces would later need them moved; the impact map and the solution are redone. |

- raiser: tech-lead
- blocks: true
- kind: impact
- answer: 
- round: 1
- applies-to: 1
- targets: PDC-07
- from: impact-questions Q2
- provisional: A. mk47app-api is in: it checks and keeps each recorded offer, with the shop's agreement confirmation, who recorded it and when. mk47app-console records an offer by calling mk47app-api, and does not keep offers itself. Sources: the signed PRD line 156 leaves which services hold the record to this map; the intake line 39 says showing the offer, claiming a coupon and redemption come next, and the service catalogue line 16 makes mk47app-api the backend for coupon claim and redemption. Limit: no source names mk47app-api as the home of offers; this is a judgement from those lines.

## Q3 — How does recording an offer roll out? · round 1, 3 of 4

- question: How do sign-in and offer recording, contract CTR-01 between mk47app-api and mk47app-console, reach the console and its operator?
- scenario: Neither repo holds product code, the item is not released and deployment is out of scope. Someone acting chose the order the two repos merge in and what is switched on, and a rollout is always yours to decide.
- example: mk47app-console and mk47app-api build at once against the signed contract CTR-01; mk47app-api merges first, then mk47app-console; nothing is switched or deployed, and the two are tried together with the test operator and the test shop.
- recommendation: A — With nothing released, a switch protects no one, and waiting for the API first only lengthens the work. Merging the API first means the console never sends to a service that cannot accept.
- rests-on: the item is not released and deployment is out of scope [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints and § non-goals]; neither repo holds product code [observed: docs/impact/INIT-MK47APP-002.md § repos]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Both repos build at once against the signed contract; mk47app-api merges first, then mk47app-console; there is no on/off switch and nothing is deployed. | Parallel work fits the 2 week budget with no switching code. | The two are first tried together only when both are built, and a release would need its own rollout decision. |
| **B** | mk47app-api is built and merged first, and mk47app-console starts after it, with no on/off switch. | The console is built against the real service from the start. | The work runs one after the other inside the 2 week budget. |
| **C** | Both build at once, and the console's recording screen stays behind a switch, off until mk47app-api is merged. | Either repo can merge first. | The switch is extra code to build, test and later remove for an item that is not released. |

- raiser: tech-lead
- blocks: true
- kind: rollout
- answer: 
- round: 1
- applies-to: 1
- targets: PDC-04
- from: solution-questions Q3
- provisional: mk47app-console and mk47app-api build at once against the signed contract CTR-01; mk47app-api merges first, then mk47app-console; nothing is switched or deployed, and the two are tried together with the test operator and the test shop. (Option A, chosen by the coordinator bot after the human replied "you think and decide".)

## Q4 — The reply is lost after the offer is kept · round 1, 4 of 4

- question: What should happen when mk47app-api keeps an offer but its reply never reaches mk47app-console?
- scenario: You accepted that a lost reply can leave an offer recorded for this item, but you did not choose the design. Someone acting first answered that mk47app-api uses its own time limit; candidate 1 then moved to a latest time that mk47app-console sends, set on mk47app-api's clock. Your answer to Q5 chose none of its options, and the choice of clock was never put to you.
- example: mk47app-console sends the latest time an offer may be kept, on mk47app-api's clock, and mk47app-api keeps nothing after it. With no reply in 10 seconds the operator is told it was not recorded, and an unchanged repeat is the same attempt.
- recommendation: A — It is the only one-call design that also stops a late request, and C costs more without removing the lost-reply case. The clock being set back is a rare case the solution records as an accepted risk.
- rests-on: requirement REQ-05 (a failed attempt leaves nothing recorded) says nothing is recorded then or later [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § requirements]; the owner accepted the lost-reply miss for this item only [observed: docs/solution/INIT-MK47APP-002-questions.md Q5]; mk47app-api's clock is not reset between a reply and the next attempt [assumed: ASM-18]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | One call. mk47app-console sends the latest time the offer may be kept, 8 seconds after the operator asks, on mk47app-api's clock; mk47app-api keeps nothing after it; an unchanged repeat is the same attempt. | One call; a request that arrives late is not kept; it is what candidate 1 says. | A lost reply can still leave a recorded offer; a late request can be kept if mk47app-api's clock is set back in between. |
| **B** | One call, with mk47app-api's own time limit under 10 seconds, counted from when the request reaches it. | No time is sent, and it is the answer first given for you. | A request held up on the way is kept after the operator was told it failed, which your acceptance does not cover. |
| **C** | Two calls. mk47app-api holds the offer and keeps it only when a second call arrives in time. | A lost first reply or a late request records nothing, with no reliance on clocks. | An extra call, a held state and its expiry to build in the 2 week budget; losing the second reply still leaves a recorded offer. |

- raiser: tech-lead
- blocks: true
- kind: solution-design
- answer: 
- round: 1
- applies-to: 1
- targets: PDC-24
- from: solution-questions Q4
- provisional: mk47app-api keeps no offer after its own time limit under 10 seconds; mk47app-console reports failure when no reply arrives, and a repeat with unchanged parts and confirmation is the same attempt, recorded once. A reply lost after the offer is kept, with no retry, leaves a recorded offer the operator was told was not recorded; requirement REQ-05 is not met in that case, and this must be closed before real shops are used.
