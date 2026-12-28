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

# Solution review — INIT-MK47APP-002: Operator creates an offer for a shop (promoted solution, round 5)

## rows

| Row | Verdict | Quote | Why |
|---|---|---|---|
| D1 | PASS | "mk47app-console shows no list or history of offers, and clears the stated parts after a recorded outcome (requirement REQ-10)." | All eleven requirements land. The refusals (REQ-02, REQ-03, REQ-07, REQ-08, REQ-11) are decided in mk47app-api (SLD-03) and worded in mk47app-console; REQ-09 lands in mk47app-api (SLD-01); REQ-01, REQ-04, REQ-05, REQ-06 and REQ-10 land in both. Whether REQ-05 is met is D8. |
| D2 | PASS | "\| provider \| mk47app-api \|" | One contract, one provider, and the impact map has it in. |
| D3 | PASS | "mk47app-api merges first, so that the console never sends to a service that cannot accept." | No cycle: the repo that accepts comes before the repo that sends. |
| D4 | PASS | "The repo holds no product code at 36763b9, so there is no use site." | Checked on develop: mk47app-console at 36763b9 and mk47app-api at 5c5c842 hold no product code. Limit: the row asks for a use site and makes no exception for an empty repo; it is read as met because the absence is true and called out, and decision packet Q1 and Q2 record the owner putting both repos in. |
| D5 | PASS | "No match at 6199c03, harness files excluded." | Both outs challenged with wider searches than the map's (see outs). The catalogue lists no interface and declares neither repo a consumer of one. |
| D6 | PASS | "\| traces to \| no PRD contract row; the question is Q1. Requirements REQ-01 to REQ-11 \|" | The PRD names no contract. Contract CTR-01 carries its question, Q1 of the question log. |
| D7 | PASS | "extension; not breaking, as no consumer relies on anything yet" | A first version removes and tightens nothing. The provider merges first, nothing is deployed and nothing reaches users. |
| D8 | ACCEPTED | "The owner has accepted this miss for this item, in these words: "I accept the lost-reply miss of REQ-05 for this item."" | Requirement REQ-05 (a failed attempt leaves nothing recorded) is not met when the reply to a kept offer is lost. The owner accepted that miss (question log Q5) and the solution carries it in its callouts. The clock case is a separate risk the owner accepted until release (decision packet Q5), and the solution now says so. The other risks have mitigations. |

## outs

- mk47app-web: agree. No product code at 6199c03, so no call, event, data, library or setting links it to the change; the catalogue describes it for shoppers, who see nothing in this item. 'token' was searched too and matches only the harness's own workflow and script under .github (GITHUB_TOKEN, .github/workflows/prayog.yml line 33), which is no link to CTR-01, so it is left out of the recorded searches. Searched: offer, coupon, redeem, redemption, shop, deal, fetch, subscribe, publish, topic, kafka, queue, websocket, webhook, schema, mk47app-api, mk47app-console, login, session, jwt, CTR-01, retrofit, openapi, database, clock, operator. No match outside harness files.
- mk47app-shopper: agree. No product code at b878745, so no call, event, data, library or setting links it to the change; the catalogue describes it for shoppers, who see nothing in this item. 'token' was searched too and matches only the harness's own workflow and script under .github (GITHUB_TOKEN, .github/workflows/prayog.yml line 33), which is no link to CTR-01, so it is left out of the recorded searches. Searched: offer, coupon, redeem, redemption, shop, deal, fetch, subscribe, publish, topic, kafka, queue, websocket, webhook, schema, mk47app-api, mk47app-console, login, session, jwt, CTR-01, retrofit, openapi, database, clock, operator. No match outside harness files.

## risks

| From | Threatens | Why | Mitigation |
|---|---|---|---|
| SLD-02 | REQ-05 | when mk47app-api keeps the offer in time and its reply does not reach the operator's screen, the operator is told it was not recorded and the offer stays recorded | none removes it; the owner accepted this miss for this item (question log Q5), and an unchanged repeat corrects the message |
| SLD-05 | REQ-05 | if mk47app-api's clock is set back between the reply the time was taken from and the attempt, a request held up past its limit can be kept after the operator was told it failed | it takes both a clock set back and a delayed request; the owner accepted it for this item only until release (decision packet Q5), and SLD-02, the callouts and ASM-18 now say so, with its sign and fallback. The planned trial sets the two clocks apart but does not set one back, so it does not test this case |
| SLD-04 | REQ-07 | mk47app-api cannot see that a part changed after the confirmation | mk47app-console drops the confirmation on any change and has to test it; mk47app-api refuses an attempt without one |
| SLD-01 | REQ-01 | no one is named to set up the test operator, and until then every attempt is refused | the signed PRD accepts this (PDC-30), and the solution lists the operator in its environment and callouts |

Sensitivity points (these do not fail a row):

- SLD-02 touches REQ-05: the latest time has to hold when the offer is committed, not only when the request is checked: a check that passes just before the limit and a commit that ends after 10 seconds keeps an offer already reported as failed. The api's spec has to say so.
- SLD-05 touches REQ-05: the limit counts from the ask on the screen, while the api's time arrives through the console's server; the console's spec has to say where that time is held and how elapsed time is measured. Drift over a long idle session eats into the 2 seconds left, so 'never keeps a late offer' holds only while drift stays under them.
- SLD-02 touches REQ-06: two sendings of one attempt can reach mk47app-api together, so keeping one record per identity has to be atomic; and a repeat of a kept attempt has to be answered as recorded before the dates are checked again, or a repeat after midnight is refused.
- SLD-02 touches REQ-06: the identity of a failed attempt has to outlive the failure on the screen: after a lost reply, a page reload, a new sign-in or a confirmation given again makes the retry a second offer.
- CTR-01 touches REQ-01: the contract does not say what mk47app-api answers when a known identity arrives with different parts; answering 'recorded' would report parts that were never kept. The contract has to name this case.
- SLD-01 touches REQ-08: the console's rules redirect a 401 to the login page, and SLD-01 needs message MSG-07 shown there; the console's spec has to carry it.
- SLD-01 touches REQ-09: mk47app-api becomes a token issuer, which its architecture rules reserve for an identity service; its spec has to record the departure, and who is kept depends on the signing key staying secret.
- SLD-02 touches REQ-05: the solution does not say that the offer, the agreement confirmation, who and when are kept together or not at all; the requirement does, so the api's spec has to carry it.

Non-risk: SLD-03 (mk47app-api decides every refusal) is sound, as no other caller can record what must be refused.

## callouts

- The impact map is not signed yet, and it still says its Q1 and Q2 were answered by someone acting, although decision packet Q1 and Q2 record the owner confirming both: this judgement may change if the map does; signed as it is, the map would carry a false statement about who decided, so its author should correct it before the gate.
- The promoted solution is not signed yet: this judgement holds for the commit read only.
- The author folded the owner's packet answers after round 4, so this round judges the folded text: packet Q4, Q5 and Q6 are carried as the packet records them: nothing in the packet is left to fold; a pass here still leads to the fold step by the contract, with no change waiting for it.
- The four app repos hold no product code: no in or out verdict is shown by code; D4 and D5 rest on that absence and on recorded answers.
- Packet Q3 (rollout) records the owner's words as 'build both together, merge the API first'; the copy that reached this run is marked as of unestablished author, and the solution's report that the coordinator vouched for them has no source in the files: this run cannot confirm that the owner gave them; the owner should confirm before the gate. The words also do not mention the switch, the deployment or the joint trial, which rest on the acting answer and the PRD. D7 is judged on the rollout itself.
- This run was launched with the fixed brief only, but the runtime also copied in short replies of the owner to the coordinator, the bot team's rules file (CLAUDE.md above the repos, which the read list refuses as out of scope) and the user's own settings: no author reasoning was in them and no row rests on them.
- An earlier review of the promoted solution was committed (8164091) and withdrawn (e0384f0): it is not counted in the history; this run did not open it. This run did read the round 4 review, for the history, and repeats its findings only where it checked them again.

## recommendation

pass: no row fails; D8 is accepted, not passed. The owner's packet answers are already folded.

1. D1 to D7 PASS.
2. D8 ACCEPTED: the owner accepted the lost-reply miss of requirement REQ-05 for this item (question log Q5); the other risks have mitigations.

## manifest

```json
{
  "item": "INIT-MK47APP-002",
  "stage": "promoted",
  "round": 5,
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
    },
    {
      "round": 3,
      "stage": "candidate-1",
      "outcome": "pass",
      "failed": []
    },
    {
      "round": 4,
      "stage": "promoted",
      "outcome": "pass",
      "failed": []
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
      "commit": "5a6afd733e5d51c531818ad661acce4eae212409",
      "status": "unsigned"
    },
    {
      "artifact": "solution",
      "repo": "mk47app/mk47app-design",
      "path": "docs/solution/INIT-MK47APP-002.md",
      "commit": "5a6afd733e5d51c531818ad661acce4eae212409",
      "status": "unsigned"
    }
  ],
  "callouts": [
    {
      "source": "impact",
      "what": "the impact map is not signed yet, and it still says its Q1 and Q2 were answered by someone acting, although decision packet Q1 and Q2 record the owner confirming both",
      "effect": "this judgement may change if the map does; signed as it is, the map would carry a false statement about who decided, so its author should correct it before the gate"
    },
    {
      "source": "solution",
      "what": "the promoted solution is not signed yet",
      "effect": "this judgement holds for the commit read only"
    },
    {
      "source": "solution",
      "what": "the author folded the owner's packet answers after round 4, so this round judges the folded text: packet Q4, Q5 and Q6 are carried as the packet records them",
      "effect": "nothing in the packet is left to fold; a pass here still leads to the fold step by the contract, with no change waiting for it"
    },
    {
      "source": "code",
      "what": "the four app repos hold no product code",
      "effect": "no in or out verdict is shown by code; D4 and D5 rest on that absence and on recorded answers"
    },
    {
      "source": "solution-decisions",
      "what": "packet Q3 (rollout) records the owner's words as 'build both together, merge the API first'; the copy that reached this run is marked as of unestablished author, and the solution's report that the coordinator vouched for them has no source in the files",
      "effect": "this run cannot confirm that the owner gave them; the owner should confirm before the gate. The words also do not mention the switch, the deployment or the joint trial, which rest on the acting answer and the PRD. D7 is judged on the rollout itself"
    },
    {
      "source": "judge",
      "what": "this run was launched with the fixed brief only, but the runtime also copied in short replies of the owner to the coordinator, the bot team's rules file (CLAUDE.md above the repos, which the read list refuses as out of scope) and the user's own settings",
      "effect": "no author reasoning was in them and no row rests on them"
    },
    {
      "source": "solution-review",
      "what": "an earlier review of the promoted solution was committed (8164091) and withdrawn (e0384f0)",
      "effect": "it is not counted in the history; this run did not open it. This run did read the round 4 review, for the history, and repeats its findings only where it checked them again"
    }
  ],
  "read": [
    "../mk47app-api/constitution/architecture.mdc",
    "../mk47app-console/constitution/nextjs-bff-server-auth.mdc",
    "../mk47app-meta/.prayog/programme.json",
    "../mk47app-meta/.prayog/service-catalog-mk47app.yaml",
    "../mk47app-meta/docs/prd/INIT-MK47APP-002.md",
    "../mk47app-shopper/.github/workflows/prayog.yml",
    "../mk47app-shopper/.gitmodules",
    "../mk47app-web/.github/workflows/prayog.yml",
    "../mk47app-web/.gitmodules",
    ".claude/skills/review-solution/SKILL.md",
    ".claude/skills/review-solution/references/solution-review-schema.md",
    "docs/impact/INIT-MK47APP-002-questions.md",
    "docs/impact/INIT-MK47APP-002.md",
    "docs/solution/INIT-MK47APP-002-decisions.md",
    "docs/solution/INIT-MK47APP-002-questions.md",
    "docs/solution/INIT-MK47APP-002-review.md",
    "docs/solution/INIT-MK47APP-002.md",
    "prayog-skills/delivery-contract.yaml",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/code-access.md",
    "prayog-skills/references/decision-packet.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/judge-context.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/sources.md"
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
      "note": "no product code at 6199c03, so no call, event, data, library or setting links it to the change; the catalogue describes it for shoppers, who see nothing in this item. 'token' was searched too and matches only the harness's own workflow and script under .github (GITHUB_TOKEN, .github/workflows/prayog.yml line 33), which is no link to CTR-01, so it is left out of the recorded searches",
      "searched": [
        "offer",
        "coupon",
        "redeem",
        "redemption",
        "shop",
        "deal",
        "fetch",
        "subscribe",
        "publish",
        "topic",
        "kafka",
        "queue",
        "websocket",
        "webhook",
        "schema",
        "mk47app-api",
        "mk47app-console",
        "login",
        "session",
        "jwt",
        "CTR-01",
        "retrofit",
        "openapi",
        "database",
        "clock",
        "operator"
      ]
    },
    {
      "repo": "mk47app-shopper",
      "verdict": "agree",
      "note": "no product code at b878745, so no call, event, data, library or setting links it to the change; the catalogue describes it for shoppers, who see nothing in this item. 'token' was searched too and matches only the harness's own workflow and script under .github (GITHUB_TOKEN, .github/workflows/prayog.yml line 33), which is no link to CTR-01, so it is left out of the recorded searches",
      "searched": [
        "offer",
        "coupon",
        "redeem",
        "redemption",
        "shop",
        "deal",
        "fetch",
        "subscribe",
        "publish",
        "topic",
        "kafka",
        "queue",
        "websocket",
        "webhook",
        "schema",
        "mk47app-api",
        "mk47app-console",
        "login",
        "session",
        "jwt",
        "CTR-01",
        "retrofit",
        "openapi",
        "database",
        "clock",
        "operator"
      ]
    }
  ],
  "risks": [
    {
      "from": "SLD-02",
      "threatens": "REQ-05",
      "why": "when mk47app-api keeps the offer in time and its reply does not reach the operator's screen, the operator is told it was not recorded and the offer stays recorded",
      "mitigation": "none removes it; the owner accepted this miss for this item (question log Q5), and an unchanged repeat corrects the message"
    },
    {
      "from": "SLD-05",
      "threatens": "REQ-05",
      "why": "if mk47app-api's clock is set back between the reply the time was taken from and the attempt, a request held up past its limit can be kept after the operator was told it failed",
      "mitigation": "it takes both a clock set back and a delayed request; the owner accepted it for this item only until release (decision packet Q5), and SLD-02, the callouts and ASM-18 now say so, with its sign and fallback. The planned trial sets the two clocks apart but does not set one back, so it does not test this case"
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
      "why": "the latest time has to hold when the offer is committed, not only when the request is checked: a check that passes just before the limit and a commit that ends after 10 seconds keeps an offer already reported as failed. The api's spec has to say so"
    },
    {
      "from": "SLD-05",
      "touches": "REQ-05",
      "why": "the limit counts from the ask on the screen, while the api's time arrives through the console's server; the console's spec has to say where that time is held and how elapsed time is measured. Drift over a long idle session eats into the 2 seconds left, so 'never keeps a late offer' holds only while drift stays under them"
    },
    {
      "from": "SLD-02",
      "touches": "REQ-06",
      "why": "two sendings of one attempt can reach mk47app-api together, so keeping one record per identity has to be atomic; and a repeat of a kept attempt has to be answered as recorded before the dates are checked again, or a repeat after midnight is refused"
    },
    {
      "from": "SLD-02",
      "touches": "REQ-06",
      "why": "the identity of a failed attempt has to outlive the failure on the screen: after a lost reply, a page reload, a new sign-in or a confirmation given again makes the retry a second offer"
    },
    {
      "from": "CTR-01",
      "touches": "REQ-01",
      "why": "the contract does not say what mk47app-api answers when a known identity arrives with different parts; answering 'recorded' would report parts that were never kept. The contract has to name this case"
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
    },
    {
      "from": "SLD-02",
      "touches": "REQ-05",
      "why": "the solution does not say that the offer, the agreement confirmation, who and when are kept together or not at all; the requirement does, so the api's spec has to carry it"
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
        "text": "D8 ACCEPTED: the owner accepted the lost-reply miss of requirement REQ-05 for this item (question log Q5); the other risks have mitigations.",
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
