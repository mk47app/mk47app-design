---
contract-version: "3"
skill: review-solution
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-design
role: tech-lead
lane: solution
act: judge
actor: claude-code
actor-type: agent
on-behalf-of: kmanoj845
contributors: none
model: claude-opus-5-6
---

# Solution review — INIT-MK47APP-002: Operator creates an offer for a shop (candidate 1, round 3)

## rows

| Row | Verdict | Quote | Why |
|---|---|---|---|
| D1 | PASS | "mk47app-console shows no list or history of offers, and clears the stated parts after a recorded outcome (requirement REQ-10)." | All eleven requirements land. REQ-02, REQ-03, REQ-08, REQ-09 and REQ-11 land in mk47app-api (SLD-01, SLD-03), with the messages in mk47app-console; REQ-01, REQ-04, REQ-05, REQ-06, REQ-07 and REQ-10 land in both. This row is about landing; whether REQ-05 is met is D8. |
| D2 | PASS | "\| provider \| mk47app-api \|" | One contract, one provider, and the impact map has it in. |
| D3 | PASS | "mk47app-api merges first, so that the console never sends to a service that cannot accept." | No cycle. The repo that accepts comes before the repo that sends. |
| D4 | PASS | "The repo holds no product code at 36763b9, so there is no use site." | Confirmed on develop: mk47app-console at 36763b9 and mk47app-api at 5c5c842 hold only docs placeholders, submodules and harness files. Each in row carries its question (Q1, Q2 of the impact log). Limit: the row asks for a use site and makes no exception for an empty repo; it is read as met because the absence is true and called out. |
| D5 | PASS | "No match at 6199c03, harness files excluded." | Both outs challenged with wider searches than the map's (see outs). The catalogue lists no interface and declares neither repo a consumer of one. |
| D6 | PASS | "\| traces to \| no PRD contract row; the question is Q1. Requirements REQ-01 to REQ-11 \|" | The PRD names no contract. Contract CTR-01 carries its question, Q1, recorded as answered by the owner. |
| D7 | PASS | "extension; not breaking, as no consumer relies on anything yet" | A first version removes and tightens nothing. The provider merges first and nothing reaches users. |
| D8 | ACCEPTED | "The owner has accepted this miss for this item, in these words: "I accept the lost-reply miss of REQ-05 for this item."" | Requirement REQ-05 (a failed attempt leaves nothing recorded) is still not met when the reply to a kept offer is lost. The owner accepted that miss for this item (Q5), and candidate 1 carries it in its callouts. The second finding of round 2, clocks that must agree, is answered by SLD-05 and by the trial in the order. Every other risk has a mitigation. |

Carried from round 2: D8. The lost reply is accepted by the owner (Q5), not fixed. The reliance on two clocks agreeing is resolved.

## outs

- mk47app-web: agree. No product code at 6199c03, so nothing links it to the change; the matches for shop, schema, login, token and the repo names are in harness files only. Searched: offer, coupon, redeem, redemption, shop, deal, fetch, subscribe, topic, kafka, websocket, schema, mk47app-api, mk47app-console, login, CTR-01, retrofit, openapi, database, clock. No match outside harness files.
- mk47app-shopper: agree. No product code at b878745, so nothing links it to the change; the matches for shop, schema, login, token and the repo names are in harness files only. Searched: offer, coupon, redeem, redemption, shop, deal, fetch, subscribe, topic, kafka, websocket, schema, mk47app-api, mk47app-console, login, CTR-01, retrofit, openapi, database, clock. No match outside harness files.

## risks

| From | Threatens | Why | Mitigation |
|---|---|---|---|
| SLD-02 | REQ-05 | when mk47app-api keeps the offer in time and its reply does not reach the operator's screen, the operator is told it was not recorded and the offer stays recorded | none removes it; the owner accepted this miss for this item (Q5), and an unchanged repeat corrects the message |
| SLD-05 | REQ-05 | if mk47app-api's clock is set back between the reply the time was taken from and the attempt, a request held up past 10 seconds can be kept after the operator was told it failed | the two clocks no longer have to agree, so it takes both a clock set back and a late request; the joint trial tests a held-back attempt with the clocks set apart; ASM-18 records what is left, with its sign and its fallback. This is not part of what the owner accepted in Q5 |
| SLD-04 | REQ-07 | mk47app-api cannot see that a part changed after the confirmation | mk47app-console drops the confirmation on any change and has to test it; mk47app-api refuses an attempt without one |
| SLD-01 | REQ-01 | no one is named to set up the test operator, and until then every attempt is refused | the signed PRD accepts this (PDC-30), and the solution lists the operator in its environment and callouts |

Sensitivity points (these do not fail a row):

- SLD-02 touches REQ-05: the latest time has to be tested when the offer is committed, not when the request is checked: a check that passes at 8 seconds and a commit that ends after 10 keeps an offer already reported as failed. The api's spec has to say so.
- SLD-05 touches REQ-05: the limit is counted from the ask on the screen, and the api's time arrives through the console's server; the console's spec has to say where that time is held and how elapsed time is measured. Over a long idle session a console clock that runs fast eats into the 2 seconds left, so 'never keeps a late one' holds only while the drift stays under them.
- SLD-02 touches REQ-06: the identity of a failed attempt has to outlive the failure on the screen; if it is lost, for example by a page reload or a new sign-in, a repeat after a lost reply becomes a second offer.
- SLD-01 touches REQ-08: the console's rules redirect a 401 to the login page, and SLD-01 needs message MSG-07 shown there; the console's spec has to carry it.
- SLD-01 touches REQ-09: mk47app-api becomes a token issuer, which its architecture rules reserve for an identity service; its spec has to record the departure, and who is kept depends on the signing key staying secret.

Non-risk: SLD-03 (mk47app-api decides every refusal) is sound, as no other caller can record what must be refused.

## callouts

- The impact map is not signed yet: this judgement may change if the map does.
- Candidate 1 is not signed yet: this judgement holds for the commit read only.
- The four app repos hold no product code: no in or out verdict is shown by code; D4 and D5 rest on that absence and on the answers to impact questions Q1 and Q2.
- The owner's acceptance in Q5 is recorded as the owner's from a sentence the coordinator drafted; this run can read the record, not the conversation: D8 is ACCEPTED on that record and covers the lost reply only; the gate prints it again for its decider.
- Q4 was answered with mk47app-api's own time limit; candidate 1 uses a latest time that mk47app-console sends (SLD-02, SLD-05), which was option A of Q5, and the owner's answer to Q5 chose no option; using mk47app-api's clock was never asked: the choice of design is not the owner's; the decision packet puts it to the owner.

## recommendation

pass: no row fails; D8 is accepted, not passed.

1. D1 to D7 PASS.
2. D8 ACCEPTED: the owner accepted the lost-reply miss of requirement REQ-05 for this item (Q5); the other risks have mitigations.

## manifest

```json
{
  "item": "INIT-MK47APP-002",
  "stage": "candidate-1",
  "round": 3,
  "history": [
    {
      "round": 1,
      "stage": "candidate-1",
      "outcome": "findings",
      "failed": [
        "D1",
        "D8"
      ]
    },
    {
      "round": 2,
      "stage": "candidate-1",
      "outcome": "findings",
      "failed": [
        "D8"
      ]
    }
  ],
  "carried": [
    {
      "row": "D8",
      "status": "resolved",
      "quote": "The owner has accepted this miss for this item, in these words: \"I accept the lost-reply miss of REQ-05 for this item.\""
    }
  ],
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
      "commit": "6271202cc2a76fddbdde13bf5d8083d0311d130b",
      "status": "unsigned"
    },
    {
      "artifact": "solution-candidate",
      "repo": "mk47app/mk47app-design",
      "path": "docs/solution/INIT-MK47APP-002/1.md",
      "commit": "6271202cc2a76fddbdde13bf5d8083d0311d130b",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "impact",
      "what": "the impact map is not signed yet",
      "effect": "this judgement may change if the map does"
    },
    {
      "source": "solution-candidate",
      "what": "candidate 1 is not signed yet",
      "effect": "this judgement holds for the commit read only"
    },
    {
      "source": "code",
      "what": "the four app repos hold no product code",
      "effect": "no in or out verdict is shown by code; D4 and D5 rest on that absence and on the answers to impact questions Q1 and Q2"
    },
    {
      "source": "questions",
      "what": "the owner's acceptance in Q5 is recorded as the owner's from a sentence the coordinator drafted; this run can read the record, not the conversation",
      "effect": "D8 is ACCEPTED on that record and covers the lost reply only; the gate prints it again for its decider"
    },
    {
      "source": "questions",
      "what": "Q4 was answered with mk47app-api's own time limit; candidate 1 uses a latest time that mk47app-console sends (SLD-02, SLD-05), which was option A of Q5, and the owner's answer to Q5 chose no option; using mk47app-api's clock was never asked",
      "effect": "the choice of design is not the owner's; the decision packet puts it to the owner"
    }
  ],
  "read": [
    "../mk47app-api/constitution/architecture.mdc",
    "../mk47app-console/constitution/nextjs-bff-server-auth.mdc",
    "../mk47app-meta/.prayog/service-catalog-mk47app.yaml",
    "../mk47app-meta/docs/prd/INIT-MK47APP-002.md",
    ".claude/skills/review-solution/SKILL.md",
    ".claude/skills/review-solution/references/solution-review-schema.md",
    "docs/impact/INIT-MK47APP-002-questions.md",
    "docs/impact/INIT-MK47APP-002.md",
    "docs/solution/INIT-MK47APP-002-questions.md",
    "docs/solution/INIT-MK47APP-002-review.md",
    "docs/solution/INIT-MK47APP-002/1.md",
    "prayog-skills/delivery-contract.yaml",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/code-access.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/judge-context.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/stop.md"
  ],
  "judge": {
    "mode": "sub-agent",
    "brief": "Run /review-solution INIT-MK47APP-002 in the repo at /home/manojkumar/projects/mk47app/mk47app-design. Read only the files your read scope allows; you have no other context.",
    "at": "/home/manojkumar/projects/mk47app/mk47app-design"
  },
  "code_access": [
    "workspace"
  ],
  "rows": [
    {
      "id": "D1",
      "verdict": "PASS",
      "quote": "mk47app-console shows no list or history of offers, and clears the stated parts after a recorded outcome (requirement REQ-10)."
    },
    {
      "id": "D2",
      "verdict": "PASS",
      "quote": "| provider | mk47app-api |"
    },
    {
      "id": "D3",
      "verdict": "PASS",
      "quote": "mk47app-api merges first, so that the console never sends to a service that cannot accept."
    },
    {
      "id": "D4",
      "verdict": "PASS",
      "quote": "The repo holds no product code at 36763b9, so there is no use site."
    },
    {
      "id": "D5",
      "verdict": "PASS",
      "quote": "No match at 6199c03, harness files excluded."
    },
    {
      "id": "D6",
      "verdict": "PASS",
      "quote": "| traces to | no PRD contract row; the question is Q1. Requirements REQ-01 to REQ-11 |"
    },
    {
      "id": "D7",
      "verdict": "PASS",
      "quote": "extension; not breaking, as no consumer relies on anything yet"
    },
    {
      "id": "D8",
      "verdict": "ACCEPTED",
      "quote": "The owner has accepted this miss for this item, in these words: \"I accept the lost-reply miss of REQ-05 for this item.\"",
      "question": "Q5",
      "reason": "I accept the lost-reply miss of REQ-05 for this item."
    }
  ],
  "outs": [
    {
      "repo": "mk47app-web",
      "verdict": "agree",
      "note": "no product code at 6199c03, so nothing links it to the change; the matches for shop, schema, login, token and the repo names are in harness files only",
      "searched": [
        "offer",
        "coupon",
        "redeem",
        "redemption",
        "shop",
        "deal",
        "fetch",
        "subscribe",
        "topic",
        "kafka",
        "websocket",
        "schema",
        "mk47app-api",
        "mk47app-console",
        "login",
        "CTR-01",
        "retrofit",
        "openapi",
        "database",
        "clock"
      ]
    },
    {
      "repo": "mk47app-shopper",
      "verdict": "agree",
      "note": "no product code at b878745, so nothing links it to the change; the matches for shop, schema, login, token and the repo names are in harness files only",
      "searched": [
        "offer",
        "coupon",
        "redeem",
        "redemption",
        "shop",
        "deal",
        "fetch",
        "subscribe",
        "topic",
        "kafka",
        "websocket",
        "schema",
        "mk47app-api",
        "mk47app-console",
        "login",
        "CTR-01",
        "retrofit",
        "openapi",
        "database",
        "clock"
      ]
    }
  ],
  "risks": [
    {
      "from": "SLD-02",
      "threatens": "REQ-05",
      "why": "when mk47app-api keeps the offer in time and its reply does not reach the operator's screen, the operator is told it was not recorded and the offer stays recorded",
      "mitigation": "none removes it; the owner accepted this miss for this item (Q5), and an unchanged repeat corrects the message"
    },
    {
      "from": "SLD-05",
      "threatens": "REQ-05",
      "why": "if mk47app-api's clock is set back between the reply the time was taken from and the attempt, a request held up past 10 seconds can be kept after the operator was told it failed",
      "mitigation": "the two clocks no longer have to agree, so it takes both a clock set back and a late request; the joint trial tests a held-back attempt with the clocks set apart; ASM-18 records what is left, with its sign and its fallback. This is not part of what the owner accepted in Q5"
    },
    {
      "from": "SLD-04",
      "threatens": "REQ-07",
      "why": "mk47app-api cannot see that a part changed after the confirmation",
      "mitigation": "mk47app-console drops the confirmation on any change and has to test it; mk47app-api refuses an attempt without one"
    },
    {
      "from": "SLD-01",
      "threatens": "REQ-01",
      "why": "no one is named to set up the test operator, and until then every attempt is refused",
      "mitigation": "the signed PRD accepts this (PDC-30), and the solution lists the operator in its environment and callouts"
    }
  ],
  "sensitivity": [
    {
      "from": "SLD-02",
      "touches": "REQ-05",
      "why": "the latest time has to be tested when the offer is committed, not when the request is checked: a check that passes at 8 seconds and a commit that ends after 10 keeps an offer already reported as failed. The api's spec has to say so"
    },
    {
      "from": "SLD-05",
      "touches": "REQ-05",
      "why": "the limit is counted from the ask on the screen, and the api's time arrives through the console's server; the console's spec has to say where that time is held and how elapsed time is measured. Over a long idle session a console clock that runs fast eats into the 2 seconds left, so 'never keeps a late one' holds only while the drift stays under them"
    },
    {
      "from": "SLD-02",
      "touches": "REQ-06",
      "why": "the identity of a failed attempt has to outlive the failure on the screen; if it is lost, for example by a page reload or a new sign-in, a repeat after a lost reply becomes a second offer"
    },
    {
      "from": "SLD-01",
      "touches": "REQ-08",
      "why": "the console's rules redirect a 401 to the login page, and SLD-01 needs message MSG-07 shown there; the console's spec has to carry it"
    },
    {
      "from": "SLD-01",
      "touches": "REQ-09",
      "why": "mk47app-api becomes a token issuer, which its architecture rules reserve for an identity service; its spec has to record the departure, and who is kept depends on the signing key staying secret"
    }
  ],
  "recommend": {
    "action": "pass",
    "reasons": [
      {
        "id": "1",
        "text": "D1 to D7 PASS.",
        "rows": [
          "D1",
          "D2",
          "D3",
          "D4",
          "D5",
          "D6",
          "D7"
        ]
      },
      {
        "id": "2",
        "text": "D8 ACCEPTED: the owner accepted the lost-reply miss of requirement REQ-05 for this item (Q5); the other risks have mitigations.",
        "rows": [
          "D8"
        ]
      }
    ]
  },
  "handoff": {
    "stage": "review-solution",
    "outcome": "pass"
  }
}
```
