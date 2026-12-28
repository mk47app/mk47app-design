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

# Solution review — INIT-MK47APP-002: Operator creates an offer for a shop (candidate 1, round 1)

## rows

| Row | Verdict | Quote | Why |
|---|---|---|---|
| D1 | FAIL | "No recorded offer and no record of who did what is shown to them through the product" | Requirement REQ-10 (no recorded offer is shown to anyone) lands in no impacted repo. The impact map cites it only as the reason mk47app-web and mk47app-shopper are out, its graph lists REQ-01 to REQ-09 and REQ-11, and the solution never names it. It binds the two repos that hold and answer about offers: mk47app-api must return none, mk47app-console must show none. The other ten requirements land. |
| D2 | PASS | "\| provider \| mk47app-api \|" | One contract, one provider, and that provider is in. |
| D3 | PASS | "mk47app-api merges first, so that the console never sends to a service that cannot accept." | No cycle. The repo that accepts comes before the repo that sends. |
| D4 | PASS | "The repo holds no product code at 36763b9, so there is no use site." | Confirmed on develop: mk47app-console at 36763b9 and mk47app-api at 5c5c842 hold only docs placeholders and harness files. No use site exists to cite, none is claimed, and each in row carries its question (Q1, Q2). Limit: the row's wording asks for a use site and makes no exception for an empty repo; this verdict reads it as met because the claim of no code is true and called out. |
| D5 | PASS | "No match at 6199c03, harness files excluded." | Both outs challenged with wider searches than the map's (see outs). The catalogue declares neither a consumer of an interface this item changes. |
| D6 | PASS | "\| traces to \| no PRD contract row; the question is Q1. Requirements REQ-01 to REQ-09 and REQ-11 \|" | The PRD names no contract. CTR-01 carries its question, answered by the owner. |
| D7 | PASS | "extension; not breaking, as no consumer relies on anything yet" | A first version removes and tightens nothing. The provider merges first and nothing reaches users. |
| D8 | FAIL | "Requirement REQ-05 is not met in the lost-reply case, and this must be closed before real shops are used." | The paper states a requirement it does not meet and names no mitigation inside this item. Q4 was answered by someone acting, so the owner has not accepted the miss. A second case with the same result, a request that arrives late, is not named at all. |

## outs

- mk47app-web: agree. No product code at 6199c03, so nothing links it to the change. Searched: offer, coupon, redeem, redemption, shop, deal, fetch, subscribe, topic, kafka, websocket, schema, mk47app-api, mk47app-console. No match outside harness files.
- mk47app-shopper: agree. No product code at b878745, so nothing links it to the change. Searched: offer, coupon, redeem, redemption, shop, deal, fetch, subscribe, topic, kafka, websocket, schema, mk47app-api, mk47app-console. No match outside harness files.

## risks

| From | Threatens | Why | Mitigation |
|---|---|---|---|
| SLD-02 | REQ-05 | when the reply is lost after mk47app-api keeps the offer and the operator does not repeat the same attempt, the offer stays recorded although MSG-05 said it was not; a repeat with a part changed is a new attempt, so it leaves the first offer in place too | none: fails D8 |
| SLD-02 | REQ-05 | the limit is mk47app-api's own and the paper does not say when it starts; if it starts on receipt, a request held up on the way can be kept after the console's 10 seconds have ended and the operator was told it failed | none: fails D8 |
| SLD-04 | REQ-07 | mk47app-api cannot see that a part changed after the confirmation | SLD-04 makes mk47app-console drop the confirmation on any change and test it, and mk47app-api refuses an attempt without one |
| SLD-01 | REQ-01 | no one is named to set up the test operator, and until then every attempt is refused | the signed PRD accepts this (PDC-30), and the solution lists the operator in its environment and callouts |

Sensitivity points (these do not fail a row):

- SLD-01 touches REQ-08: with sign-in in front of recording, a person who cannot sign in, or whose token has expired, must still see MSG-07; the console's rules send a 401 to the login page instead.
- CTR-01 touches REQ-06: the attempt's identity decides what is recorded once, yet the contract's two listed contents do not name it or say which repo creates it.
- SLD-03 touches REQ-03: mk47app-api decides which shops are known and what today is there, but the data list gives the shop and its local time no owner (REQ-11 also rests on this).

Non-risk: SLD-03 (mk47app-api decides every refusal) is sound, as no other caller can record what must be refused.

## callouts

- The impact map is not signed yet: this judgement may change if the map does.
- Candidate 1 is not signed yet: this judgement holds for the commit read only.
- The four app repos hold no product code: no in or out verdict is shown by code; D4 and D5 rest on that absence and on the answers to impact questions Q1 and Q2.

## recommendation

findings: D1 and D8 fail.

1. D1: REQ-10 lands in no impacted repo. Say what mk47app-api and mk47app-console each do to meet it, in the solution's parts and in what CTR-01 may return.
2. D8: REQ-05 is not met when a reply is lost. Change the design so that it is met, or have the owner accept the miss in person. An acting answer (Q4) is not that acceptance.
3. D8: a request that arrives late can be kept after the operator was told it failed. Say what the time limit is measured from, so that nothing is kept after the console's 10 seconds.

## manifest

```json
{
  "item": "INIT-MK47APP-002",
  "stage": "candidate-1",
  "round": 1,
  "history": [],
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
      "commit": "3943b0cd8a5f9b92c3a38c349ea682a4058c8207",
      "status": "unsigned"
    },
    {
      "artifact": "solution-candidate",
      "repo": "mk47app/mk47app-design",
      "path": "docs/solution/INIT-MK47APP-002/1.md",
      "commit": "b2c30d2745e5a20c1c47a74781fde305258561cc",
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
    "../mk47app-meta/.prayog/programme.json",
    "../mk47app-api/constitution/architecture.mdc",
    "../mk47app-console/constitution/nextjs-bff-server-auth.mdc",
    "docs/impact/INIT-MK47APP-002.md",
    "docs/impact/INIT-MK47APP-002-questions.md",
    "docs/solution/INIT-MK47APP-002/1.md",
    "docs/solution/INIT-MK47APP-002-questions.md",
    ".claude/skills/review-solution/SKILL.md",
    ".claude/skills/review-solution/references/solution-review-schema.md",
    "prayog-skills/references/judge-context.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/code-access.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/assumptions.md",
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
      "verdict": "FAIL",
      "quote": "No recorded offer and no record of who did what is shown to them through the product"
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
      "quote": "| traces to | no PRD contract row; the question is Q1. Requirements REQ-01 to REQ-09 and REQ-11 |"
    },
    {
      "id": "D7",
      "verdict": "PASS",
      "quote": "extension; not breaking, as no consumer relies on anything yet"
    },
    {
      "id": "D8",
      "verdict": "FAIL",
      "quote": "Requirement REQ-05 is not met in the lost-reply case, and this must be closed before real shops are used."
    }
  ],
  "outs": [
    {
      "repo": "mk47app-web",
      "verdict": "agree",
      "note": "no product code at 6199c03, so nothing links it to the change",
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
        "mk47app-console"
      ]
    },
    {
      "repo": "mk47app-shopper",
      "verdict": "agree",
      "note": "no product code at b878745, so nothing links it to the change",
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
        "mk47app-console"
      ]
    }
  ],
  "risks": [
    {
      "from": "SLD-02",
      "threatens": "REQ-05",
      "why": "when the reply is lost after mk47app-api keeps the offer and the operator does not repeat the same attempt, the offer stays recorded although MSG-05 said it was not; a repeat with a part changed is a new attempt, so it leaves the first offer in place too"
    },
    {
      "from": "SLD-02",
      "threatens": "REQ-05",
      "why": "the limit is mk47app-api's own and the paper does not say when it starts; if it starts on receipt, a request held up on the way can be kept after the console's 10 seconds have ended and the operator was told it failed"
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
      "from": "SLD-01",
      "touches": "REQ-08",
      "why": "with sign-in in front of recording, a person who cannot sign in, or whose token has expired, must still see MSG-07; the console's rules send a 401 to the login page instead"
    },
    {
      "from": "CTR-01",
      "touches": "REQ-06",
      "why": "the attempt's identity decides what is recorded once, yet the contract's two listed contents do not name it or say which repo creates it"
    },
    {
      "from": "SLD-03",
      "touches": "REQ-03",
      "why": "mk47app-api decides which shops are known and what today is there, but the data list gives the shop and its local time no owner (REQ-11 also rests on this)"
    }
  ],
  "recommend": {
    "action": "findings",
    "reasons": [
      {
        "id": "1",
        "text": "D1: REQ-10 lands in no impacted repo. Say what mk47app-api and mk47app-console each do to meet it, in the solution's parts and in what CTR-01 may return.",
        "rows": [
          "D1"
        ]
      },
      {
        "id": "2",
        "text": "D8: REQ-05 is not met when a reply is lost. Change the design so that it is met, or have the owner accept the miss in person. An acting answer (Q4) is not that acceptance.",
        "rows": [
          "D8"
        ]
      },
      {
        "id": "3",
        "text": "D8: a request that arrives late can be kept after the operator was told it failed. Say what the time limit is measured from, so that nothing is kept after the console's 10 seconds.",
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
