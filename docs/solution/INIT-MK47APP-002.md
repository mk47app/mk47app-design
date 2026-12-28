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
on-behalf-of: kmanoj845
contributors: claude-code
model: claude-sonnet-5-6
---

# Solution — INIT-MK47APP-002: Operator creates an offer for a shop

## summary

The local operator records an offer in mk47app-console, and mk47app-api signs the operator in, checks each attempt and keeps the offer. One new interface carries both sign-in and recording: contract CTR-01 (recording an offer). Both repos build at once against the signed contract, mk47app-api merges first, and nothing is switched on or deployed. No recorded offer and no record of who did what is shown to anyone (requirement REQ-10). mk47app-console limits how late an offer may be kept, on mk47app-api's clock, so a late request is not kept even when the two clocks differ. Two cases do not meet requirement REQ-05 (a failed attempt leaves nothing recorded). First, if an offer is kept in time but the reply does not reach the operator's screen, the offer stays recorded although the operator was told it was not. A repeat with nothing changed corrects the message; nothing removes the offer. The owner has accepted this miss for this item (question log Q5). Second, if mk47app-api's clock is set back between the reply the time was taken from and the attempt, a request held up past its limit can be kept after the operator was told it failed (ASM-18). The owner has accepted this risk for this item only until release (decision packet Q5). The owner's reason for this design, in their words: "I chose candidate 1 because it passed review and is the simplest to build within the 2 weeks." (decision packet Q6).

## context

| Repo | Part |
|---|---|
| mk47app-console | the operator's screen: sign-in, stating the offer part by part, confirming the shop's agreement, showing the outcome; it shows no recorded offer |
| mk47app-api | signs the operator in, refuses what must be refused, keeps the offer with the agreement confirmation, who and when; it gives none of this back |

mk47app-console calls mk47app-api over contract CTR-01. mk47app-web and mk47app-shopper are out, as the impact map says. The signed PRD (product requirements document) names no contract and says there is no new boundary between services. The impact map has a call between two repos, and the answer to Q1 carries contract CTR-01 here without reopening the PRD.

## contracts

### CTR-01 — recording an offer

| Field | Value |
|---|---|
| api | mk47app-api |
| type | api |
| provider | mk47app-api |
| consumers | mk47app-console |
| version | 1 (new interface) |
| compatibility | extension; not breaking, as no consumer relies on anything yet |
| rollout | mk47app-console and mk47app-api build at once against the signed contract CTR-01; mk47app-api merges first, then mk47app-console; nothing is switched or deployed, and the two are tried together with the test operator and the test shop (question log Q3; decision packet Q3; the owner's later confirmation is in the callouts) |
| traces to | no PRD contract row; the question is Q1. Requirements REQ-01 to REQ-11 |

- Signing the test operator in, and the signed token that results, or a refusal.
- One attempt to record an offer: the identity of the attempt, which mk47app-console creates; the latest time the offer may be kept, which mk47app-console sets on mk47app-api's clock; the parts and the agreement confirmation. Its outcome is recorded, refused with each thing wrong, or failed.

Every reply carries mk47app-api's current time, which mk47app-console uses to set the latest time (SLD-05). The latest time belongs to one sending, not to the identity of the attempt: a repeat carries a new one. A repeat of an attempt already kept is answered as recorded.

It has no operation that reads an offer back, and no outcome carries an offer's parts, who recorded it or when. mk47app-api returns none of these by any other route. mk47app-console shows no list or history of offers, and clears the stated parts after a recorded outcome (requirement REQ-10).

## decisions

### SLD-01 — Who signs the test operator in?

- Drivers: requirement REQ-08 (anyone else is refused); requirement REQ-09 (who recorded each offer is kept); the programme has no identity service.
- Options:

| Option | Pros | Cons |
|---|---|---|
| mk47app-api signs in and issues a signed token | it refuses others itself and keeps who from an identity it checked | a sign-in call joins the interface, and mk47app-api takes the issuer role its rules describe as separate |
| mk47app-console signs in and issues a token mk47app-api verifies | recording stays the only call | the console becomes the identity issuer |
| mk47app-console signs in and calls with a shared key and a name | least to build | who is kept on the console's word |

- Chosen: mk47app-api signs in and issues a signed token (Q2).
- Consequences: mk47app-console keeps the token in its server session and sends it with each attempt. A person who cannot sign in, or whose token is expired or refused, sees message MSG-07 (this person cannot record an offer), including where mk47app-console's rules send them to the login page (requirement REQ-08). mk47app-api is an issuer for this item, which departs from its rule that only an identity service issues tokens; its spec has to say so.

### SLD-02 — How is one attempt kept to one record and to the 10-second bound?

- Drivers: requirement REQ-04 (an outcome within 10 seconds); requirement REQ-05; requirement REQ-06 (one attempt sent more than once is recorded once); a request can arrive late, and the reply can be lost.
- Options:

| Option | Pros | Cons |
|---|---|---|
| one call, one identity per attempt, and a latest time to keep sent by mk47app-console | simplest build; a request that arrives late is not kept | a lost reply leaves a recorded offer the operator was told was not recorded, until a repeat corrects the message |
| mk47app-api holds the offer and keeps it only on a second call in time | a lost first reply or a late request records nothing, with no reliance on clocks | an extra call, a held state and its expiry; losing the second reply still misses requirement REQ-05 |
| reword requirement REQ-05 so that no reply is told as "not confirmed" | the operator is never told something untrue | reopens the signed PRD and its gate |
| as the first, and mk47app-console then tells mk47app-api to drop an attempt it reported as failed | removes the kept offer whenever the two can still reach each other | the offer is recorded until then, and stays if the drop does not arrive, so requirement REQ-05 is still missed; it adds a way to remove a recorded offer, and the signed PRD puts withdrawing out of scope; a repeat after a failure would have to be a new attempt, against Q4; mk47app-api would have to remember failed attempts, which the PRD says are not kept |

- Chosen: one call, one identity per attempt, and a latest time to keep. The owner chose it (decision packet Q4; their whole reply was "A").
- Consequences: mk47app-console sets the latest time at 8 seconds after the operator asks on the screen, not after its server receives the request. This leaves 2 seconds for the reply. It reports failure when no reply has arrived at 10 seconds. mk47app-api keeps nothing after the latest time, however late the request arrives. mk47app-console creates the identity of an attempt. A repeat with unchanged parts and confirmation is the same attempt, recorded once, and is answered as recorded if it was kept. A change to any part, a new confirmation, or another record after a recorded outcome makes a new attempt.
- The miss: An offer kept in time whose reply does not reach the operator's screen stays recorded, and if the operator then changes a part and records again, both offers stay. Requirement REQ-05 is not met in that case. In my judgement no design removes it while the screen and the store can lose contact, because whichever message is sent last can be lost. The owner has accepted this miss for this item, in these words: "I accept the lost-reply miss of REQ-05 for this item." (question log Q5; the coordinator drafted the sentence). That acceptance covers that miss only. The late request on a reset clock (ASM-18) is accepted separately, in the owner's words: "I accept the clock risk for this item only until release, to be settled again before real shops are used." (decision packet Q5; the coordinator drafted the sentence). Requirement REQ-05 and its message are to be settled again before real shops are used; this condition is the design's, set by someone acting.

### SLD-03 — Which repo decides that an attempt is refused?

- Drivers: requirements REQ-02, REQ-03, REQ-07, REQ-08 and REQ-11 (the refusals); the impact map has mk47app-api checking and keeping each offer.
- Options:

| Option | Pros | Cons |
|---|---|---|
| mk47app-api decides every refusal | one place decides, whoever calls | each refusal takes a call |
| mk47app-console decides, mk47app-api only keeps | quicker feedback | another caller could record what must be refused |

- Chosen: mk47app-api decides every refusal.
- Consequences: contract CTR-01 names each refusal so that mk47app-console can show its message. Whether a shop is known and what "today" is where the shop is are mk47app-api's to decide.

### SLD-04 — Where is a confirmation dropped when a part changes?

- Drivers: requirement REQ-07 (a confirmation counts only for the parts as they stood when given); parts are stated and changed in the console before anything is sent.
- Options:

| Option | Pros | Cons |
|---|---|---|
| mk47app-console drops the confirmation on any change, and sends it with the parts | the operator sees it at once; one call per attempt | mk47app-api cannot see that a part changed after confirming |
| mk47app-api records each confirmation against the parts before the attempt | mk47app-api enforces the whole rule | one more call and something more to keep |

- Chosen: mk47app-console drops the confirmation on any change.
- Consequences: mk47app-api refuses an attempt sent without a confirmation. The rest of requirement REQ-07 is mk47app-console's to meet and to test.

### SLD-05 — On whose clock is the latest time set?

- Drivers: requirement REQ-05; the two repos are separate services and nothing says their clocks agree.
- Options:

| Option | Pros | Cons |
|---|---|---|
| mk47app-console's clock, with a stated tolerance between the two | nothing added to the interface | a clock difference larger than the margin keeps an offer after the operator was told it failed; the tolerance has to be checked wherever the two run |
| mk47app-api's clock, taken from the time carried in its latest reply plus what mk47app-console has measured since | the two clocks need not agree; delay in that reply only makes the limit earlier | every reply carries a time; a clock of mk47app-api that is reset between that reply and the attempt shifts the limit |
| mk47app-api counts from when the request reaches it | no time is sent | a request that arrives late is kept |

- Chosen: mk47app-api's clock, taken from its latest reply.
- Consequences: the first attempt after sign-in uses the time in the sign-in reply. The limit can fall early by the delay of that reply, which refuses an attempt and never keeps a late one. It rests on mk47app-api's clock not being reset in between (ASM-18).

## order

1. mk47app-api
2. mk47app-console

Both can start at once against the signed contract CTR-01. mk47app-api merges first, so that the console never sends to a service that cannot accept. The two are then tried together with the test operator and the test shop. That trial includes, with the two clocks set apart, an attempt held back past its latest time: it must not be kept.

## cross-cutting

- Identity: the token mk47app-api issues (SLD-01). Time: the latest time to keep is on mk47app-api's clock (SLD-05).
- Errors: mk47app-api names the outcome; mk47app-console words it for the operator. Offer text: untrusted input, kept and treated as plain text in both repos.

## callouts

- The signed PRD names no contract and says there is no new boundary. Contract CTR-01 is carried on the answer to Q1, recorded as the owner's from wording the coordinator drafted. The PRD still has to carry it, or the check or judge may refuse the trace.
- Requirement REQ-05 is not met when an offer is kept in time and its reply does not reach the operator's screen (SLD-02). The owner has accepted this miss for this item (question log Q5), from wording the coordinator drafted. It is the accepted part of row D8 of the solution review.
- The rollout and the lost-reply design were first answered by someone acting (question log Q3 and Q4). Decision packet Q3 and Q4 record the owner's answers to both. The owner has since confirmed the rollout in a message typed in the coordinator chat and relayed by the coordinator, verbatim and in full: "This is my decision for the rollout: build both repos together, merge mk47app-api first, with no on/off switch and nothing deployed, then try the two together." It covers the merge order, no switch, nothing deployed and the trial of the two together that the rollout of contract CTR-01 states. Decision packet Q3 still records the shorter words, "build both together, merge the API first": the coordinator reports that `prayog ask amend` refused to add the message there (`bad-numbering`), so this paper carries it. This run did not see the chat itself; the runtime copied into it a message with the same words, marked as what the user said to the coordinator session. The solution review (round 5) was made before the message, so its statement that the rollout answer could not be confirmed does not take it into account.
- Nobody has checked that mk47app-api's clock is not reset between a reply and the next attempt (ASM-18), or that the operator can record offers in a web console (ASM-16). Both are accepted risks. The owner has accepted the ASM-18 risk for this item only until release, to be settled again before real shops are used (decision packet Q5).
- The service catalogue lists no interface for mk47app-api, so the interface name of contract CTR-01 is this paper's. The impact map, candidate 1 and its evaluation are not signed yet. No one is named to set up the test operator, and until that is done every attempt is refused.

## manifest

```json
{
  "item": "INIT-MK47APP-002",
  "sources": [
    {
      "artifact": "prd",
      "repo": "mk47app/mk47app-meta",
      "path": "docs/prd/INIT-MK47APP-002.md",
      "commit": "fafcc55302955ca25a6f3ae30084f20f0962225c",
      "status": "signed"
    },
    {
      "artifact": "impact",
      "repo": "mk47app/mk47app-design",
      "path": "docs/impact/INIT-MK47APP-002.md",
      "commit": "43b26ed6f47e2e34c4148cc11ee65a9d532be232",
      "status": "unsigned"
    },
    {
      "artifact": "solution-candidate",
      "repo": "mk47app/mk47app-design",
      "path": "docs/solution/INIT-MK47APP-002/1.md",
      "commit": "6271202cc2a76fddbdde13bf5d8083d0311d130b",
      "status": "unsigned"
    },
    {
      "artifact": "solution-evaluation",
      "repo": "mk47app/mk47app-design",
      "path": "docs/solution/INIT-MK47APP-002/evaluation.md",
      "commit": "432c8ef7ce6eb93e9d9575b590785aae757e18d3",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "prd",
      "what": "the PRD names no contract and says there is no new boundary",
      "effect": "contract CTR-01 rests on the answer to Q1 until the PRD carries it"
    },
    {
      "source": "review-solution",
      "ref": "D8",
      "what": "requirement REQ-05 is not met when an offer is kept in time and the reply does not reach the operator's screen; the owner has accepted this miss for this item only (question log Q5)",
      "effect": "the operator is told an offer was not recorded when it was, and the offer stays recorded; settle before real shops are used",
      "accepted_by": "owner"
    },
    {
      "source": "solution-decisions",
      "what": "decision packet Q3 (rollout) records the shorter words 'build both together, merge the API first'; the owner has since confirmed the rollout, in a message relayed by the coordinator, verbatim and in full: 'This is my decision for the rollout: build both repos together, merge mk47app-api first, with no on/off switch and nothing deployed, then try the two together.' It is carried here and not in the packet; the solution review (round 5) was made before it",
      "effect": "the rollout is the owner's decision; the record of the confirmation is this paper's, from the coordinator's relay"
    },
    {
      "source": "catalog",
      "what": "the catalogue lists no interface for mk47app-api",
      "effect": "the interface name of contract CTR-01 is this paper's"
    },
    {
      "source": "prd",
      "what": "no one is named to set up the test operator",
      "effect": "until then every attempt to record is refused"
    },
    {
      "source": "impact",
      "what": "the impact map is not signed yet",
      "effect": "the solution may change if the impact does"
    },
    {
      "source": "assumption",
      "ref": "ASM-16",
      "what": "nobody has checked that the operator can record offers in a web console",
      "effect": "if false, a phone surface is needed and the repos change"
    },
    {
      "source": "assumption",
      "ref": "ASM-18",
      "what": "nobody has checked that mk47app-api's clock is not reset between a reply and the next attempt; the owner has accepted this risk for this item only until release (decision packet Q5)",
      "effect": "if false, an offer can be refused in time or kept after the operator was told it failed; settle again before real shops are used",
      "accepted_by": "owner"
    },
    {
      "source": "solution-candidate",
      "what": "the candidate is not signed yet",
      "effect": "this solution holds for the commit read only"
    },
    {
      "source": "solution-evaluation",
      "what": "the evaluation is not signed yet",
      "effect": "this solution holds for the commit read only"
    },
    {
      "source": "author",
      "what": "this run had the bot team's rules file, CLAUDE.md in the folder above the repos, in context as its instructions; it is outside the read scope and so is not in the read list",
      "effect": "no content of this paper rests on it"
    }
  ],
  "read": [
    "../mk47app-meta/docs/prd/INIT-MK47APP-002.md",
    "../mk47app-meta/.prayog/service-catalog-mk47app.yaml",
    "../mk47app-meta/.prayog/programme.json",
    "../mk47app-api/constitution/architecture.mdc",
    "../mk47app-console/constitution/nextjs-bff-server-auth.mdc",
    "docs/impact/INIT-MK47APP-002.md",
    "docs/solution/INIT-MK47APP-002-questions.md",
    ".claude/skills/write-solution/SKILL.md",
    ".claude/skills/write-solution/references/solution-schema.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/code-access.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/ids.md",
    "prayog-skills/references/stop.md",
    "prayog-skills/references/escalation.md",
    "docs/solution/INIT-MK47APP-002-review.md",
    "docs/solution/INIT-MK47APP-002/1.md",
    "docs/solution/INIT-MK47APP-002/evaluation.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/delivery-contract.yaml",
    "docs/solution/INIT-MK47APP-002-decisions.md",
    "docs/solution/INIT-MK47APP-002.md"
  ],
  "code_access": [
    "workspace"
  ],
  "contracts": [
    {
      "id": "CTR-01",
      "api": "mk47app-api",
      "type": "api",
      "provider": "mk47app-api",
      "consumers": [
        "mk47app-console"
      ],
      "version": 1,
      "breaking": false,
      "compatibility": "extension",
      "rollout": "mk47app-console and mk47app-api build at once against the signed contract CTR-01; mk47app-api merges first, then mk47app-console; nothing is switched or deployed, and the two are tried together with the test operator and the test shop",
      "q": "Q1",
      "asked": {
        "rollout": "Q3"
      }
    }
  ],
  "decisions": [
    {
      "id": "SLD-01",
      "question": "Who signs the test operator in?",
      "drivers": [
        "REQ-08: anyone else is refused",
        "REQ-09: who recorded each offer is kept",
        "the programme has no identity service"
      ],
      "options": [
        {
          "name": "api signs in",
          "pros": "it refuses others and keeps who from a checked identity",
          "cons": "a sign-in call, and the api takes the issuer role"
        },
        {
          "name": "console signs in and issues a token",
          "pros": "recording stays the only call",
          "cons": "the console becomes the identity issuer"
        },
        {
          "name": "shared key and a name",
          "pros": "least to build",
          "cons": "who is kept on the console's word"
        }
      ],
      "chosen": "api signs in",
      "consequences": "the console keeps the token server side; the api departs from its rule that only an identity service issues tokens; a failed sign-in or an expired or refused token shows MSG-07",
      "q": "Q2"
    },
    {
      "id": "SLD-02",
      "question": "How is one attempt kept to one record and to the 10-second bound?",
      "drivers": [
        "REQ-04: an outcome within 10 seconds",
        "REQ-05: a failed attempt records nothing",
        "REQ-06: one attempt records once",
        "a request can arrive late and a reply can be lost"
      ],
      "options": [
        {
          "name": "one call with a latest time to keep",
          "pros": "simplest build; a late request is not kept",
          "cons": "a lost reply leaves a recorded offer reported as not recorded, until a repeat corrects the message"
        },
        {
          "name": "hold, then keep on a second call",
          "pros": "a lost first reply or late request records nothing, without clocks",
          "cons": "an extra call and held state; losing the second reply still misses REQ-05"
        },
        {
          "name": "reword REQ-05",
          "pros": "the operator is never told something untrue",
          "cons": "reopens the signed PRD"
        },
        {
          "name": "one call, then drop an attempt reported as failed",
          "pros": "removes the kept offer whenever the two can still reach each other",
          "cons": "REQ-05 is still missed; adds removal of a recorded offer, which the PRD puts out of scope; a repeat becomes a new attempt, against Q4; failed attempts would have to be remembered"
        }
      ],
      "chosen": "one call with a latest time to keep",
      "consequences": "the console creates the attempt identity and sets the latest time 8 seconds after the operator asks; the api keeps nothing after it; unchanged repeats are one attempt; REQ-05 is not met when the reply to a kept offer is lost, which the owner has accepted for this item only; the owner chose this design (decision packet Q4); a request kept late because the api's clock was set back also misses REQ-05, which the owner has accepted for this item only until release (decision packet Q5)",
      "q": "Q5"
    },
    {
      "id": "SLD-03",
      "question": "Which repo decides that an attempt is refused?",
      "drivers": [
        "REQ-02, REQ-03, REQ-07, REQ-08, REQ-11: the refusals",
        "the impact map has the api checking and keeping each offer"
      ],
      "options": [
        {
          "name": "api decides",
          "pros": "one place, whoever calls",
          "cons": "each refusal takes a call"
        },
        {
          "name": "console decides",
          "pros": "quicker feedback",
          "cons": "another caller could record what must be refused"
        }
      ],
      "chosen": "api decides",
      "consequences": "contract CTR-01 names each refusal; the console words it"
    },
    {
      "id": "SLD-04",
      "question": "Where is a confirmation dropped when a part changes?",
      "drivers": [
        "REQ-07: a confirmation counts only for the parts as they stood",
        "parts are changed in the console before anything is sent"
      ],
      "options": [
        {
          "name": "console drops it",
          "pros": "seen at once; one call per attempt",
          "cons": "the api cannot see a change made after confirming"
        },
        {
          "name": "api records confirmations",
          "pros": "the api enforces the whole rule",
          "cons": "one more call and something more to keep"
        }
      ],
      "chosen": "console drops it",
      "consequences": "the api refuses an attempt without a confirmation; the rest of REQ-07 is the console's"
    },
    {
      "id": "SLD-05",
      "question": "On whose clock is the latest time set?",
      "drivers": [
        "REQ-05: a failed attempt records nothing, then or later",
        "nothing says the two services' clocks agree"
      ],
      "options": [
        {
          "name": "console's clock with a stated tolerance",
          "pros": "nothing added to the interface",
          "cons": "a larger clock difference keeps a late offer; the tolerance has to be checked wherever the two run"
        },
        {
          "name": "api's clock, from its latest reply",
          "pros": "the clocks need not agree; delay only makes the limit earlier",
          "cons": "every reply carries a time; a reset of the api's clock shifts the limit"
        },
        {
          "name": "api counts from receipt",
          "pros": "no time is sent",
          "cons": "a late request is kept"
        }
      ],
      "chosen": "api's clock, from its latest reply",
      "consequences": "every CTR-01 reply carries the api's time; the limit can fall early and never keeps a late offer"
    }
  ],
  "order": [
    "mk47app-api",
    "mk47app-console"
  ],
  "data": [
    {
      "entity": "offer with its agreement confirmation, who and when",
      "owner": "mk47app-api"
    },
    {
      "entity": "the known shop (the preloaded test shop) and its local date",
      "owner": "mk47app-api"
    },
    {
      "entity": "test operator",
      "owner": "mk47app-api"
    }
  ],
  "environment": [
    "a store for offers",
    "a key to sign tokens",
    "the test operator set up in advance",
    "the test shop preloaded"
  ],
  "spikes": [],
  "assumptions": [
    {
      "id": "ASM-16",
      "assumption": "the local operator can record offers in a web console where they work",
      "kind": "bet",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "PM",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Carried from the impact map; no operator has been interviewed",
      "if_false": "a phone surface is needed and mk47app-web or mk47app-shopper comes in",
      "shown_false_by": "the operator cannot record an offer in the console from where they meet the shop"
    },
    {
      "id": "ASM-18",
      "assumption": "mk47app-api's clock is not reset between the reply mk47app-console took its time from and the keeping of the offer",
      "kind": "bet",
      "evidence": "assumed",
      "kills_shape": false,
      "confirm_by": {
        "who": "tech-lead",
        "stage": "release"
      },
      "status": "accepted-risk",
      "status_note": "Accepted by the owner for this item only until release (decision packet Q5); a reset in that interval is taken to be rare; nobody has checked it",
      "if_false": "the time limit is measured another way, such as holding the offer until a second call",
      "shown_false_by": "an offer is kept after the console reported failure for lateness, or an attempt sent in time is refused as late"
    }
  ],
  "handoff": {
    "stage": "write-solution",
    "outcome": "folded",
    "forge": {
      "title": "solution: INIT-MK47APP-002",
      "body-from": "docs/solution/INIT-MK47APP-002.md",
      "comment-from": "docs/solution/INIT-MK47APP-002-review.md",
      "includable": [
        "docs/impact/",
        "docs/solution/"
      ]
    }
  },
  "folded": [
    "Q4",
    "Q5",
    "Q6"
  ],
  "promote": {
    "q": "Q6",
    "chosen_n": 1,
    "why": "I chose candidate 1 because it passed review and is the simplest to build within the 2 weeks."
  },
  "review": {
    "cycle": 2,
    "status": "resolved",
    "entries": [
      {
        "q": "Q5",
        "from": "review unowned-con Q6-A",
        "answer": "\"I accept the clock risk for this item only until release, to be settled again before real shops are used.\" (The owner's words, verbatim, from one message that answered Q5 and Q6; the coordinator drafted the suggested text and the owner sent it.)"
      },
      {
        "q": "Q6",
        "from": "review reason-not-given Q6",
        "answer": "\"I chose candidate 1 because it passed review and is the simplest to build within the 2 weeks.\" (The owner's words, verbatim, from the same message as the Q5 answer; the coordinator drafted the suggested text and showed this entry as a one-line description, not the full body.)"
      }
    ],
    "comments": []
  }
}
```
