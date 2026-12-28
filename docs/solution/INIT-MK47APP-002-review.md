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

# Solution review — INIT-MK47APP-002: Operator creates an offer for a shop (candidate 1, round 2)

## rows

| Row | Verdict | Quote | Why |
|---|---|---|---|
| D1 | PASS | "mk47app-console shows no list or history of offers, and clears the stated parts after a recorded outcome (requirement REQ-10)." | Requirement REQ-10 (no recorded offer is shown to anyone), which failed in round 1, now lands in both impacted repos: contract CTR-01 has no read operation, mk47app-api returns none, mk47app-console shows none. The other ten requirements land in mk47app-api, mk47app-console or both. This row is about landing; whether requirement REQ-05 is met is D8. |
| D2 | PASS | "\| provider \| mk47app-api \|" | One contract, one provider, and the impact map has that provider in. |
| D3 | PASS | "mk47app-api merges first, so that the console never sends to a service that cannot accept." | No cycle. The repo that accepts comes before the repo that sends. |
| D4 | PASS | "The repo holds no product code at 36763b9, so there is no use site." | Confirmed on develop: mk47app-console at 36763b9 and mk47app-api at 5c5c842 hold only docs placeholders, submodules and harness files. No use site exists and none is claimed; each in row carries its question (Q1, Q2). Limit: the row asks for a use site and makes no exception for an empty repo. It is read as met because the absence is true and called out. |
| D5 | PASS | "No match at 6199c03, harness files excluded." | Both outs challenged with wider searches than the map's (see outs). The catalogue lists no interface and declares neither repo a consumer of one. |
| D6 | PASS | "\| traces to \| no PRD contract row; the question is Q1. Requirements REQ-01 to REQ-11 \|" | The PRD names no contract. Contract CTR-01 carries its question, Q1, recorded as answered by the owner. |
| D7 | PASS | "extension; not breaking, as no consumer relies on anything yet" | A first version removes and tightens nothing. The provider merges first and nothing reaches users. |
| D8 | FAIL | "Requirement REQ-05 is not met in that case. The owner has not accepted this miss: Q5 was answered by someone acting." | The paper states a miss of a requirement, has no mitigation for it inside this item, and says the owner has not accepted it. The late-request gap of round 1 is answered by a latest time to keep, but that rests on two clocks agreeing, with no tolerance stated and no check inside this item. |

Carried from round 1: D1 is resolved. D8 is still open: the lost reply is unchanged and not accepted by the owner; the late request is answered in part.

## outs

- mk47app-web: agree. No product code at 6199c03, so nothing links it to the change; the word token was also searched and is only in the harness workflow .github/workflows/prayog.yml, which is not a link. Searched: offer, coupon, redeem, redemption, shop, deal, fetch, subscribe, topic, kafka, websocket, schema, mk47app-api, mk47app-console, login, CTR-01, retrofit, openapi, database. No match outside harness files.
- mk47app-shopper: agree. No product code at b878745, so nothing links it to the change; the word token was also searched and is only in the harness workflow .github/workflows/prayog.yml, which is not a link. Searched: offer, coupon, redeem, redemption, shop, deal, fetch, subscribe, topic, kafka, websocket, schema, mk47app-api, mk47app-console, login, CTR-01, retrofit, openapi, database. No match outside harness files.

## risks

| From | Threatens | Why | Mitigation |
|---|---|---|---|
| SLD-02 | REQ-05 | when mk47app-api keeps the offer in time and its reply does not reach the operator's screen, the operator is told it was not recorded; with no retry, or a retry with a part changed, the first offer stays recorded | none that holds in this item: fails D8 |
| SLD-02 | REQ-05 | if the clock of mk47app-api runs behind that of mk47app-console by more than the margin left inside the 10 seconds, a late request is kept after the operator was told it failed; ASM-17 accepts this with no tolerance stated and is confirmed only at release, but this item is not released, so nothing here checks it | none that holds in this item: fails D8 |
| SLD-04 | REQ-07 | mk47app-api cannot see that a part changed after the confirmation | SLD-04 makes mk47app-console drop the confirmation on any change and test it, and mk47app-api refuses an attempt without one |
| SLD-01 | REQ-01 | no one is named to set up the test operator, and until then every attempt is refused | the signed PRD accepts this (PDC-30), and the solution lists the operator in its environment and callouts |

Sensitivity points (these do not fail a row):

- SLD-02 touches REQ-06: a repeat after a failure is the same attempt but needs a new latest time to keep; if mk47app-console resends the old one, a retry of an attempt that was not kept is always refused as late, so contract CTR-01 has to say the time belongs to each sending and not to the attempt's identity.
- SLD-01 touches REQ-08: the console's rules redirect a 401 to the login page, and SLD-01 needs message MSG-07 shown there; the console's spec has to carry it.
- SLD-01 touches REQ-09: mk47app-api becomes a token issuer, which its architecture rules reserve for an identity service; its spec has to record the departure, and who is kept depends on the signing key staying secret.

Non-risk: SLD-03 (mk47app-api decides every refusal) is sound, as no other caller can record what must be refused.

## callouts

- The impact map is not signed yet: this judgement may change if the map does.
- Candidate 1 is not signed yet: this judgement holds for the commit read only.
- The four app repos hold no product code: no in or out verdict is shown by code; D4 and D5 rest on that absence and on the answers to impact questions Q1 and Q2.

## recommendation

findings: D8 fails.

1. D8: requirement REQ-05 is still not met when the reply to a kept offer is lost. The author cannot clear this by rewording: the owner accepts the miss in person (an acting answer, Q5, is not that), or the PRD is changed.
2. D8: the latest time to keep relies on clocks nobody has checked. State the tolerance and set the latest time with that margin, and have ASM-17 checked inside this item, for example when the two repos are tried together, not at a release this item does not have.

## manifest

```json
{
  "item": "INIT-MK47APP-002",
  "stage": "candidate-1",
  "round": 2,
  "history": [
    {
      "round": 1,
      "stage": "candidate-1",
      "outcome": "findings",
      "failed": [
        "D1",
        "D8"
      ]
    }
  ],
  "carried": [
    {
      "row": "D1",
      "status": "resolved",
      "quote": "mk47app-console shows no list or history of offers, and clears the stated parts after a recorded outcome (requirement REQ-10)."
    },
    {
      "row": "D8",
      "status": "still-open",
      "quote": "Requirement REQ-05 is not met in that case. The owner has not accepted this miss: Q5 was answered by someone acting."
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
      "commit": "1e42a5e8be425ff52d2bc6a18ae6c386c818ada5",
      "status": "unsigned"
    },
    {
      "artifact": "solution-candidate",
      "repo": "mk47app/mk47app-design",
      "path": "docs/solution/INIT-MK47APP-002/1.md",
      "commit": "1e42a5e8be425ff52d2bc6a18ae6c386c818ada5",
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
    }
  ],
  "read": [
    "../mk47app-meta/docs/prd/INIT-MK47APP-002.md",
    "../mk47app-meta/.prayog/service-catalog-mk47app.yaml",
    "../mk47app-api/constitution/architecture.mdc",
    "../mk47app-console/constitution/nextjs-bff-server-auth.mdc",
    "docs/impact/INIT-MK47APP-002.md",
    "docs/impact/INIT-MK47APP-002-questions.md",
    "docs/solution/INIT-MK47APP-002/1.md",
    "docs/solution/INIT-MK47APP-002-questions.md",
    "docs/solution/INIT-MK47APP-002-review.md",
    ".claude/skills/review-solution/SKILL.md",
    ".claude/skills/review-solution/references/solution-review-schema.md",
    "prayog-skills/references/judge-context.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/code-access.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/delivery-contract.yaml"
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
      "verdict": "FAIL",
      "quote": "Requirement REQ-05 is not met in that case. The owner has not accepted this miss: Q5 was answered by someone acting."
    }
  ],
  "outs": [
    {
      "repo": "mk47app-web",
      "verdict": "agree",
      "note": "no product code at 6199c03, so nothing links it to the change; the word token was also searched and is only in the harness workflow .github/workflows/prayog.yml, which is not a link",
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
        "database"
      ]
    },
    {
      "repo": "mk47app-shopper",
      "verdict": "agree",
      "note": "no product code at b878745, so nothing links it to the change; the word token was also searched and is only in the harness workflow .github/workflows/prayog.yml, which is not a link",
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
        "database"
      ]
    }
  ],
  "risks": [
    {
      "from": "SLD-02",
      "threatens": "REQ-05",
      "why": "when mk47app-api keeps the offer in time and its reply does not reach the operator's screen, the operator is told it was not recorded; with no retry, or a retry with a part changed, the first offer stays recorded"
    },
    {
      "from": "SLD-02",
      "threatens": "REQ-05",
      "why": "if the clock of mk47app-api runs behind that of mk47app-console by more than the margin left inside the 10 seconds, a late request is kept after the operator was told it failed; ASM-17 accepts this with no tolerance stated and is confirmed only at release, but this item is not released, so nothing here checks it"
    },
    {
      "from": "SLD-04",
      "threatens": "REQ-07",
      "why": "mk47app-api cannot see that a part changed after the confirmation",
      "mitigation": "SLD-04 makes mk47app-console drop the confirmation on any change and test it, and mk47app-api refuses an attempt without one"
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
      "touches": "REQ-06",
      "why": "a repeat after a failure is the same attempt but needs a new latest time to keep; if mk47app-console resends the old one, a retry of an attempt that was not kept is always refused as late, so contract CTR-01 has to say the time belongs to each sending and not to the attempt's identity"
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
    "action": "findings",
    "reasons": [
      {
        "id": "1",
        "text": "D8: requirement REQ-05 is still not met when the reply to a kept offer is lost. The author cannot clear this by rewording: the owner accepts the miss in person (an acting answer, Q5, is not that), or the PRD is changed.",
        "rows": [
          "D8"
        ]
      },
      {
        "id": "2",
        "text": "D8: the latest time to keep relies on clocks nobody has checked. State the tolerance and set the latest time with that margin, and have ASM-17 checked inside this item, for example when the two repos are tried together, not at a release this item does not have.",
        "rows": [
          "D8"
        ]
      }
    ]
  },
  "handoff": {
    "stage": "review-solution",
    "outcome": "findings"
  }
}
```
