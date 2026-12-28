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

- status: resolved
- cycle: 2
- checked-at: 2026-12-28T12:19:35Z

## Q1 — Does mk47app-console change? · round 1, 1 of 4

- question: Is mk47app-console in, as the place where the local operator records an offer (requirement REQ-01, a complete offer is recorded)?
- scenario: The local operator states an offer part by part, and the signed PRD (product requirements document) names no app for it. Someone acting put mk47app-console in. No repo holds product code that could show it, so the choice is yours. Since this entry was written, you chose candidate 1 (question log Q6), in which mk47app-console sends each attempt, and the solution was promoted on that basis; the repos this entry cites have not changed. That no operator has been interviewed is assumption ASM-16.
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
- answer: A. in. The operator records the offer in mk47app-console. (The owner's whole reply was "A"; the words after it are option A's text, not the owner's.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-05
- from: impact-questions Q1
- provisional: A. mk47app-console is in: the local operator records offers there. mk47app-shopper and mk47app-web are not where the operator records an offer, and this answer gives neither a reason to change for this item. Source: mk47app-meta/product-foundation/vision.md line 47 (launch order: internal web console for the local operator and platform admin); the service catalogue agrees. Limit: no source says on what device the operator records offers and no operator has been interviewed, so treat that as an assumption. This does not decide mk47app-api.

## Q2 — Does mk47app-api change? · round 1, 2 of 4

- question: Is mk47app-api in, as the place where a recorded offer is kept, with the agreement confirmation, who recorded it and when?
- scenario: The operator records offers in mk47app-console, and the signed PRD (product requirements document) leaves which services hold the record to the impact map. Someone acting put mk47app-api in. No source names it as the home of offers, so the choice is yours. Since this entry was written, you chose candidate 1 (question log Q6), in which mk47app-api keeps the offer; before that you answered "Keep the API" on contract CTR-01, recording an offer (question log Q1). The repos this entry cites have not changed.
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
- answer: yes, A mk47app-api keeps the offers
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-07
- from: impact-questions Q2
- provisional: A. mk47app-api is in: it checks and keeps each recorded offer, with the shop's agreement confirmation, who recorded it and when. mk47app-console records an offer by calling mk47app-api, and does not keep offers itself. Sources: the signed PRD line 156 leaves which services hold the record to this map; the intake line 39 says showing the offer, claiming a coupon and redemption come next, and the service catalogue line 16 makes mk47app-api the backend for coupon claim and redemption. Limit: no source names mk47app-api as the home of offers; this is a judgement from those lines.

## Q3 — How does recording an offer roll out? · round 1, 3 of 4

- question: How do sign-in and offer recording, contract CTR-01 between mk47app-api and mk47app-console, reach the console and its operator?
- scenario: Neither repo holds product code, the item is not released and deployment is out of scope. Someone acting chose the order the two repos merge in and what is switched on, and a rollout is always yours to decide. Since this entry was written, the solution was promoted with that acting choice in it. The promote question (question log Q6) said the rollout was not yet yours, so choosing candidate 1 did not settle it. The facts this entry rests on have not changed.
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
- answer: build both together, merge the API first
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-04
- from: solution-questions Q3
- provisional: mk47app-console and mk47app-api build at once against the signed contract CTR-01; mk47app-api merges first, then mk47app-console; nothing is switched or deployed, and the two are tried together with the test operator and the test shop. (Option A, chosen by the coordinator bot after the human replied "you think and decide".)

## Q4 — The reply is lost after the offer is kept · round 1, 4 of 4

- question: What should happen when mk47app-api keeps an offer but its reply never reaches mk47app-console?
- scenario: You accepted that a lost reply can leave an offer recorded for this item, but you did not choose the design. Someone acting first answered that mk47app-api uses its own time limit; candidate 1 then moved to a latest time that mk47app-console sends, set on mk47app-api's clock. Your answer to Q5 chose none of its options, and the choice of clock was never put to you. Since this entry was written, you chose candidate 1 (question log Q6), which is option A here and names the clock-set-back case among its cons; the Q5 meant above is also in the question log. The answer given for you below matches option B, while the promoted solution carries option A. That mk47app-api's clock is not reset is assumption ASM-18, which nobody has checked.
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
- answer: A. One call. mk47app-console sends the latest time the offer may be kept, 8 seconds after the operator asks, on mk47app-api's clock; mk47app-api keeps nothing after it; an unchanged repeat is the same attempt. (The owner's whole reply was "A"; the words after it are option A's text, not the owner's.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-24
- from: solution-questions Q4
- provisional: mk47app-api keeps no offer after its own time limit under 10 seconds; mk47app-console reports failure when no reply arrives, and a repeat with unchanged parts and confirmation is the same attempt, recorded once. A reply lost after the offer is kept, with no retry, leaves a recorded offer the operator was told was not recorded; requirement REQ-05 is not met in that case, and this must be closed before real shops are used.

## Q5 — Is the late-request risk of candidate 1 accepted too? · round 2, 1 of 2

- question: Does the solution carry that choosing candidate 1 also accepted the case where mk47app-api's clock is set back and a late request is kept?
- scenario: At the promote question (question log Q6) you replied "A". That option's cons name two cases: a lost reply leaves a recorded offer, and a request that arrives late can be kept if mk47app-api's clock is set back. The promoted solution records your acceptance of the first only (question log Q5) and says it does not cover the second, which rests on assumption ASM-18 (the clock is not reset), checked by nobody. You have since answered entry Q4 of this packet with "A", which names the clock case among its cons; that settled the design, and the solution still needs to say whether you accept the case.
- example: For this item only, the owner accepts that if mk47app-api's clock is set back, a request arriving after its latest time can be kept although the operator was told it failed; this is settled again before real shops are used.
- recommendation: A — It needs both a clock set back and a delayed request, on test data that nothing shows. B and C add build work inside the 2 week budget to remove that.
- rests-on: the item holds test data only and shows no recorded offer [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints and requirement REQ-10]; the solution says your acceptance covers the lost reply only [observed: docs/solution/INIT-MK47APP-002.md § decisions, SLD-02]; mk47app-api's clock is not reset between a reply and the next attempt [assumed: ASM-18]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Accept it: for this item only, as a risk until release, settled again with requirement REQ-05 (a failed attempt leaves nothing recorded) before real shops are used. | No design change; the paper says what your choice of candidate 1 took on. | If the clock is set back and a request is delayed past its limit, an offer is kept although the operator was told it failed. | Decision SLD-02 no longer says the late request is outside what you accepted, and records it as accepted for this item; the ASM-18 callout is marked accepted by the owner. |
| **B** | Do not accept it: mk47app-api must measure the latest time in a way that setting its clock back does not move, and refuse an attempt it cannot measure that way. | Removes the clock case with one call and the same two repos. | More for mk47app-api to build and test in the 2 week budget, and attempts are refused after a restart of the service until the console has a new time. | Decision SLD-05 (on whose clock the latest time is set) adds that requirement on mk47app-api, and contract CTR-01 (recording an offer) names the refusal; assumption ASM-18 is reworded to match. |
| **C** | Do not accept it: mk47app-api holds the offer and keeps it only when a second call arrives in time. | A late request or a lost first reply records nothing, with no reliance on a clock. | An extra call, a held state and its expiry to build; losing the second reply still misses requirement REQ-05; it replaces the design you chose. | Decisions SLD-02 and SLD-05 and contract CTR-01 are rewritten for two calls. |

- raiser: resolve-solution
- blocks: true
- kind: solution-choice
- answer: "I accept the clock risk for this item only until release, to be settled again before real shops are used." (The owner's words, verbatim, from one message that answered Q5 and Q6; the coordinator drafted the suggested text and the owner sent it.)
- answered-by: owner
- round: 2
- applies-to: 1
- from: review unowned-con Q6-A

## Q6 — Why did candidate 1 go on? · round 2, 2 of 2

- question: What is your reason for choosing candidate 1, so the promoted solution records it?
- scenario: At the promote question (question log Q6) your whole reply was "A", and the promoted solution records its reason as the letter "A" alone. Later lanes and the solution gate then cannot see why this design was chosen, and only you can say.
- example: Candidate 1 goes on because it passed its review, needs one contract and two repos, and has the fewest parts to build in the 2 week budget.
- recommendation: A — It is the ground the recommended option of the promote question stood on, and it stays true when the data changes. B and C are narrower.
- rests-on: candidate 1 passed its review [observed: docs/solution/INIT-MK47APP-002-review.md § recommendation]; the item's budget is 2 weeks [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints]; the recorded reason is the letter "A" [observed: docs/solution/INIT-MK47APP-002.md § manifest]
- options:

| option | text | pros | cons | edit |
|---|---|---|---|---|
| **A** | Reason: it passed its review, needs one contract and two repos, and has the fewest parts to build in the 2 week budget. | Ties the choice to the budget and to the size of the work. | Says nothing about the risks taken on. | The manifest's promote reason is set to this sentence. |
| **B** | Reason: the red team (the attack on candidate 1) found no design that meets the signed PRD (product requirements document) better. | Rests on the attack that was actually run. | It is a reason for having no rival more than for choosing this design. | The manifest's promote reason is set to this sentence. |
| **C** | Reason: the item holds test data only, and the other design, holding the offer for a second call, costs more and still misses requirement REQ-05 (a failed attempt leaves nothing recorded). | Says why the alternative was turned down. | Holds only while the item has test data. | The manifest's promote reason is set to this sentence. |

- raiser: resolve-solution
- blocks: true
- kind: solution-choice
- answer: "I chose candidate 1 because it passed review and is the simplest to build within the 2 weeks." (The owner's words, verbatim, from the same message as the Q5 answer; the coordinator drafted the suggested text and showed this entry as a one-line description, not the full body.)
- answered-by: owner
- round: 2
- applies-to: 1
- from: review reason-not-given Q6
