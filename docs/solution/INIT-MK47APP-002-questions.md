---
contract-version: "3"
skill: write-solution
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-design
role: tech-lead
lane: solution
act: author
actor: claude-code
actor-type: agent
model: claude-sonnet-5-6
on-behalf-of: kmanoj845
---

# Questions — solution

## Q1 — Does the PRD gain a contract for recording an offer? · round 1, 1 of 3

- question: Should the signed PRD (product requirements document) of INIT-MK47APP-002 name a contract, contract CTR-01, for mk47app-console recording an offer with mk47app-api?
- scenario: The impact map has mk47app-console calling mk47app-api to record an offer (requirement REQ-01). The PRD names no contract, and a contract id can be minted only in the PRD, so the solution cannot create one.
- example: contract CTR-01, recording an offer: mk47app-console sends one attempt to record an offer to mk47app-api and receives its outcome, as requirement REQ-01, requirement REQ-05, requirement REQ-06 and requirement REQ-07 state.
- recommendation: A — The call crosses two repos, so it needs one signed contract, and nothing about the problem or scope has changed to justify redoing the item. If the PRD lane cannot change the signed PRD in place, take B.
- rests-on: the PRD says there is no new boundary between services and names no contract [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § contracts]; the console records an offer by calling the API [observed: docs/impact/INIT-MK47APP-002.md § graph]; re-triage is the written path for a signed PRD a later lane finds wrong [observed: prayog-skills/references/stop.md]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | The product manager adds contract CTR-01 to the signed PRD and takes that change through the PRD gate again, under the same item id. | Both repos get one agreed contract to build against, at the smallest rework. | The PRD gate runs again, and I found no written procedure for changing a signed PRD in place. |
| **B** | The item is re-triaged as revision INIT-MK47APP-002-001, whose PRD carries contract CTR-01. | It is the path the kit writes down for a signed PRD that a later lane finds wrong. | Intake, PRD work and the impact map are redone, against a 2 week budget. |
| **C** | No contract is added, and the console and the API settle the call in their own specs. | The PRD stays as signed and no gate is repeated. | The solution step requires a needed contract to be asked of the PRD, so its check or judge may refuse this, and no signed contract binds the two repos. |

- raiser: tech-lead
- blocks: true
- kind: scope
- answer: Keep the API. The design carries contract CTR-01 with this question, and the approved PRD is not reopened now. The PRD's 'no new boundary' sentence is superseded by the impact map. (Wording drafted by the coordinator; the human was asked "Do you want me to record that as your answer and continue the design?" and replied "yes".)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-07

## Q2 — Who signs the test operator in? · round 1, 2 of 3

- question: Which of mk47app-api and mk47app-console signs the test operator in, so that mk47app-api can refuse anyone else and keep who recorded each offer?
- scenario: The operator records an offer in mk47app-console, which calls mk47app-api. Anyone else must be refused (requirement REQ-08) and who recorded it must be kept (requirement REQ-09). The programme has no identity service, and the PRD (product requirements document) does not say where sign-in lives.
- example: mk47app-api signs in the one test operator and issues a signed token; mk47app-console holds it server side and sends it with each attempt, and mk47app-api refuses an attempt without a valid one.
- recommendation: A — The service that keeps the offers is then the one that decides who may record them, and the console only holds a session. It adds one sign-in call, carried on the same interface as contract CTR-01.
- rests-on: the API rules have one identity service issue signed tokens and other services only verify them [observed: mk47app-api/constitution/architecture.mdc § JWT verification]; the console rules keep a server-side session after a server-side login and call upstream services from the server [observed: mk47app-console/constitution/nextjs-bff-server-auth.mdc]; the programme lists no identity service [observed: mk47app-meta/.prayog/programme.json]; one test operator is set up in advance [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | mk47app-api holds the one test operator, signs them in and issues a signed token; mk47app-console keeps it in its server session and sends it with each offer. | mk47app-api refuses others itself and keeps who from an identity it checked. | A sign-in call joins the interface, and mk47app-api takes on the identity service role that its rules describe as separate. |
| **B** | mk47app-console signs the test operator in and issues a signed token that mk47app-api only verifies. | Recording stays the only call between the two repos. | The web console becomes the identity issuer, and any later surface would depend on it or need sign-in moved. |
| **C** | mk47app-console signs the operator in and calls mk47app-api with a shared secret key and the operator's name. | The least to build within the 2 week budget. | mk47app-api keeps who on the console's word, and it departs from the signed-token checking in its rules. |

- raiser: tech-lead
- blocks: true
- kind: solution-design
- answer: A. mk47app-api holds the one test operator, signs them in and issues a signed token; mk47app-console keeps it in its server session and sends it with each offer. (The human was asked by the coordinator "Should the API sign the operator in (option A)?" and replied "yes. continue the design".)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: PDC-30

## Q3 — How does recording an offer roll out? · round 1, 3 of 3

- question: How do sign-in and offer recording, contract CTR-01 between mk47app-api and mk47app-console, reach the console and its operator?
- scenario: Neither repo holds product code, the item is not released and deployment is out of scope. The order the two repos merge in, what mk47app-console builds against meanwhile and what is switched on for whom is the tech lead's to decide.
- example: mk47app-console and mk47app-api build at once against the signed contract CTR-01; mk47app-api merges first, then mk47app-console; nothing is switched or deployed, and the two are tried together with the test operator and the test shop.
- recommendation: A — With nothing released, a switch protects no one, and waiting for the API first only lengthens the work. Merging the API first means the console never sends to a service that cannot accept.
- rests-on: the item is not released and deployment is out of scope [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints and § non-goals]; neither repo holds product code [observed: docs/impact/INIT-MK47APP-002.md § repos]; the budget is 2 weeks in total [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Both repos build at once against the signed contract; mk47app-api merges first, then mk47app-console; there is no on/off switch and nothing is deployed. | Parallel work fits the 2 week budget with no switching code. | The two are first tried together only when both are built, and a release would need its own rollout decision. |
| **B** | mk47app-api is built and merged first, and mk47app-console starts after it, with no on/off switch. | The console is built against the real service from the start. | The work runs one after the other inside the 2 week budget. |
| **C** | Both build at once, and the console's recording screen stays behind a switch, off until mk47app-api is merged. | Either repo can merge first. | The switch is extra code to build, test and later remove for an item that is not released. |

- raiser: tech-lead
- blocks: true
- kind: rollout
- answer: mk47app-console and mk47app-api build at once against the signed contract CTR-01; mk47app-api merges first, then mk47app-console; nothing is switched or deployed, and the two are tried together with the test operator and the test shop. (Option A, chosen by the coordinator bot after the human replied "you think and decide".)
- answered-by: acting
- round: 1
- applies-to: 1
- targets: PDC-04

## Q4 — The reply is lost after the offer is kept · round 1, 4 of 4

- question: What should happen when mk47app-api keeps an offer but its reply never reaches mk47app-console?
- scenario: The operator records an offer and mk47app-console waits. The signed PRD (product requirements document) says that with no outcome in 10 seconds nothing is recorded, then or later (requirement REQ-05), but across two services the reply can be lost after mk47app-api has already kept the offer, and the PRD does not say what then.
- example: mk47app-api keeps no offer after its own time limit under 10 seconds; mk47app-console reports failure when no reply arrives, and a repeat with unchanged parts and confirmation is the same attempt, recorded once. A reply lost after the offer is kept, with no retry, leaves a recorded offer the operator was told was not recorded; requirement REQ-05 is not met in that case.
- recommendation: A — B costs another call and still leaves the same gap, and the item holds test data only, with nothing shown to anyone. C is the right choice if you will not sign a solution that misses requirement REQ-05 in this one case.
- rests-on: requirement REQ-05 says nothing is recorded then or later [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § requirements]; mk47app-console calls mk47app-api, which keeps the offer [observed: docs/impact/INIT-MK47APP-002.md § graph]; the item holds test data only and shows no recorded offer [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints and requirement REQ-10]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | mk47app-api keeps nothing after its own time limit, set under 10 seconds. With no reply, the console says the offer was not recorded; pressing record again with parts and confirmation unchanged is the same attempt, so the operator is then told it is recorded and no second copy is made. | No extra call; a retry corrects the message. | If the reply is lost and the operator does not retry, an offer stays recorded although they were told it was not. |
| **B** | As A, and the console also asks mk47app-api what became of the attempt before it reports a failure, inside the 10 seconds. | The operator is told the truth in more cases without retrying. | One more call to build and test, less time for the recording itself, and the gap stays when mk47app-api cannot be reached. |
| **C** | The product manager rewords requirement REQ-05 so that a lost reply is told as "not confirmed", before the solution is written. | The PRD then promises only what can be built. | It reopens the signed PRD and its gate, and changes a message the operator sees. |

- raiser: tech-lead
- blocks: true
- kind: solution-design
- answer: mk47app-api keeps no offer after its own time limit under 10 seconds; mk47app-console reports failure when no reply arrives, and a repeat with unchanged parts and confirmation is the same attempt, recorded once. A reply lost after the offer is kept, with no retry, leaves a recorded offer the operator was told was not recorded; requirement REQ-05 is not met in that case, and this must be closed before real shops are used.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: PDC-24

## Q5 — Do you accept that one lost reply can leave a recorded offer? · round 1, 5 of 5

- question: Do you, as the owner, accept that in one case an offer stays recorded although the operator was told it was not, for this item only?
- scenario: mk47app-api keeps the offer and its reply is lost on the way back to the operator's screen. After 10 seconds the screen must give an outcome, and it says "not recorded". Requirement REQ-05 (a failed attempt leaves nothing recorded, then or later) is then not met. In my judgement no design removes this completely while the screen and the store can lose contact: whichever message is sent last can be lost. Another step between the two services only makes the case rarer. The review of candidate 1 does not take the earlier answer, given by someone acting, as your acceptance.
- example: For this item I accept that when mk47app-api has kept an offer and the reply does not reach the operator's screen within 10 seconds, the screen says it was not recorded although it was. mk47app-api keeps nothing after the latest time mk47app-console sends with the attempt. REQ-05 and its message are settled again before real shops are used.
- recommendation: A — The item holds test data only and shows no recorded offer, so the miss harms no one now, and B costs more without removing it. C is the right choice if you will not sign a design that can ever tell the operator something untrue.
- rests-on: REQ-05 says nothing is recorded then or later [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § requirements]; mk47app-console calls mk47app-api, which keeps the offer [observed: docs/impact/INIT-MK47APP-002.md § graph]; the item holds test data only and shows no recorded offer [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints and requirement REQ-10]; an acting answer is not the owner's acceptance [observed: docs/solution/INIT-MK47APP-002-review.md § recommendation]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Accept the miss for this item. One call records the offer; mk47app-console sends the latest time it may be kept, and mk47app-api keeps nothing after it. REQ-05 and the lost-reply message are settled again before real shops are used. | The simplest build; a request that arrives late is no longer kept; the signed PRD stays as it is. | A lost reply with no retry leaves a recorded test offer the operator was told was not recorded; the time limit relies on the two services' clocks agreeing. |
| **B** | Accept a smaller miss. mk47app-api first holds the offer, and keeps it only when mk47app-console sends a second call in time; an unconfirmed offer is dropped. | A lost first reply or a late request records nothing, with no reliance on clocks agreeing. | An extra call, a held state and its expiry to build and test in the 2 week budget; losing the second reply still misses REQ-05. |
| **C** | Do not accept it. The PRD (product requirements document) is reworded so that with no reply the operator is told the offer is "not confirmed", and the PRD goes through its gate again. | The operator is never told something false, and the requirement matches what can be built. | Reopens the signed PRD, with no written procedure found for changing it in place, and delays the design. |

- raiser: tech-lead
- blocks: true
- kind: solution-design
- answer: "I accept the lost-reply miss of REQ-05 for this item." (The owner's message, verbatim and whole; the coordinator drafted the sentence and offered it, and the human sent it. It accepts that miss only. It does not choose among options A, B and C or accept anything else in them: the design in use, one call with a latest time to keep, stays the choice made by someone acting.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: SLD-02

## Q6 — Does candidate 1 go on as the design? · round 1, 6 of 6

- question: Does candidate 1, the only design left, go on as the solution of INIT-MK47APP-002, or does it go back to its author first?
- scenario: The review passed candidate 1, with requirement REQ-05 (a failed attempt leaves nothing recorded) accepted by you for the lost reply only (Q5). The red team attacked its contract and all five decisions and found no better design, so there is nothing to compare it with. Only your answer lets it go on. Two things in it are not yours yet: the rollout (Q3) and the one-call design in decision SLD-02 (how one attempt is kept to one record and to 10 seconds) were chosen by someone acting. The design also assumes that mk47app-api's clock is not reset between a reply and the next attempt (assumption ASM-18); nobody has checked that.
- example: Candidate 1 goes on as the solution of INIT-MK47APP-002. The lost-reply miss of requirement REQ-05 stays accepted for this item only, and the clock risk (ASM-18) is accepted until release.
- recommendation: A — B adds work to remove a rare clock risk on test data that nobody is shown, and it still misses requirement REQ-05 when a reply is lost. B is the right choice if you do not want to rely on a clock at all.
- rests-on: candidate 1 passed its review, with row D8 accepted and not passed [observed: docs/solution/INIT-MK47APP-002-review.md § recommendation]; the red team found no rival [observed: docs/solution/INIT-MK47APP-002/2.md § manifest]; holding the offer for a second call still misses requirement REQ-05 when the second reply is lost [observed: docs/solution/INIT-MK47APP-002/1.md § decisions]; the item holds test data only and shows no recorded offer [observed: mk47app-meta/docs/prd/INIT-MK47APP-002.md § constraints and requirement REQ-10]; mk47app-api's clock is not reset between a reply and the next attempt [assumed: ASM-18]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | Candidate 1 goes on as it stands: mk47app-api signs the operator in and keeps the offer, mk47app-console sends each attempt in one call with a latest time to keep. | It passed its review, needs one contract and two repos, and has the fewest parts to build in the 2 week budget. | A lost reply can leave a recorded offer the operator was told was not recorded, and if mk47app-api's clock is set back a request that arrives late can be kept after the operator was told it failed. |
| **B** | Candidate 1 goes back to its author to replace the one call: mk47app-api holds the offer and keeps it only when mk47app-console sends a second call in time. | A late request or a lost first reply records nothing, with no reliance on a clock being right. | An extra call, a held state and its expiry to build and test in the 2 week budget, another review round, and a lost second reply still misses requirement REQ-05. |

- raiser: tech-lead
- blocks: true
- kind: solution-choice
- answer: A. Candidate 1 goes on as it stands: mk47app-api signs the operator in and keeps the offer, mk47app-console sends each attempt in one call with a latest time to keep. (The owner's whole reply was "A"; the words after it are option A's text, not the owner's.)
- answered-by: owner
- round: 1
- applies-to: 1
- targets: X5
