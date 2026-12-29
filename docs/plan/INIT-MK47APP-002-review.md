---
contract-version: "3"
skill: review-plan
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-design
role: tech-lead
lane: plan
act: judge
actor: claude-code
actor-type: agent
on-behalf-of: kmanoj845
contributors: none
model: claude-opus-5-6
---

# Plan review — INIT-MK47APP-002: Operator creates an offer for a shop

Round 1. All six rows pass. The callouts are for the decider and the builders; none fails a row.

## rows

### P1 — PASS

- Quote: plan § order rows 1-4: mk47app-api W1, mk47app-console W1, mk47app-api W2, mk47app-console W2; plan § waiting: "No repo is still specifying."
- The two work manifests hold two waves each, and all four are in the order. The impact map has mk47app-console and mk47app-api in, mk47app-web and mk47app-shopper out, and none maybe.

### P2 — PASS

- Quote: plan § waits: "No library is needed by either repo"; the only contract in the solution is CTR-01, "type": "api"
- The work manifests name no need other than CTR-01 version 1, an interface and not a library.

### P3 — PASS

- Quote: plan § waits: "No wave switches anything on, so no wave waits for another to be live"; solution CTR-01 rollout: "mk47app-api merges first, then mk47app-console; nothing is switched or deployed"
- Read from the tasks, not only the fields: no wave has an enables field, and no task changes a flag, a deployment or a live address. mk47app-console W1 leaves the offer page empty and W2 adds the offer screen, in a repo that is deployed nowhere. The plan states the merge order that keeps the console from sending to a service that cannot accept.

### P4 — PASS

- Quote: plan § order: "Rows 1 and 2 start together, and each repo goes on to its second wave without waiting for the other repo."; mk47app-console waves 1 and 2: "needs": ["CTR-01@v1"], which is signed
- Both repos start at once, and the console waits on the signed contract and not on the api's build. The one cross-repo wait, at the final merge, is the owner's rollout. See the critical path for how close the two chains are.

### P5 — PASS

- Quote: mk47app-console spec SDC-07: "Browser acceptance checks with Playwright in tests/verify against a stand-in for mk47app-api built from the CTR-01 examples"; mk47app-api spec SDC-08: tests "run against a real PostgreSQL 16 named by `TEST_DATABASE_URL`"
- mk47app-api W1 is proved by unit tests. Its W2 is proved on a throwaway database, and TSK-W2-04 by a person on a running trial service. mk47app-console W1 builds its own stand-in (TSK-W1-04: 'ACT-16 passes against the stand-in') and W2 extends it, so neither needs a running mk47app-api. Callouts 1 to 3 say what these tests do not show.

### P6 — PASS

- Quote: plan § waiting: "No repo is still specifying."; both work manifests read as signed from their integration branches
- The waiting list is empty and rightly so: both in repos have a signed work manifest.

## critical-path

mk47app-console W1, then mk47app-console W2, as the plan names it. With each repo's waves built one after the other, that is 8 tasks in mk47app-console against 7 in mk47app-api. No wave is sized, so the lead is one task.

mk47app-api W1 then W2 is nearly as long, and it ends in a verify run by a person before its integrate gate. mk47app-console's final merge waits for that merge, so this chain sets the finish if it runs longer.

No wait in either chain is avoidable: both start at once, and the merge order is the owner's rollout.

## callouts

1. The plan closes ASM-29 as confirmed and observed, but its first half (the console sends Content-Type application/json) is only required by CTR-01's openapi.yaml; a search of the console's signed spec, work manifest and test cases finds no mention of the header. Effect: the console's own waves can pass without the header, and every sign-in and attempt would then be refused by mk47app-api; the builder of TSK-W1-03 and TSK-W2-01 should set it and the stand-in should refuse a request without it, or it shows only in checks against a running mk47app-api.
2. mk47app-api W2 cannot be tested until a person supplies a PostgreSQL 16 image and a throwaway database (its spec, waves; make test fails without TEST_DATABASE_URL); the plan names a database only for the verify run and the trial. Effect: mk47app-api W2 stops at its first task if this is not ready when W1 ends.
3. mk47app-api's spec (SDC-08) has a person run the store tests again on the migrated database before the trial, and mk47app-console's spec says CI does not run its scripts until a person adds them to .github/; the plan mentions neither. Effect: two steps for a person are missing from the plan's list; no wave's order changes.
4. The critical path rests on 8 tasks against 7, and mk47app-api's chain also holds a run by a person before its integrate gate, which mk47app-console's final merge waits for. Effect: mk47app-api can as easily be the chain that sets the finish; a slip in either should be treated as critical.
5. The plan is not signed yet: it was read from this lane's branch. Effect: this review holds for the commit read only.
6. The launch brief was the fixed one, but the runtime also put in context the bot team's rules file, the user's global instructions and memory index, the reviewer role's instructions and earlier messages of the user to the coordinator session. Effect: they are outside the read scope; none describes this plan or its author's reasons, and no verdict rests on them.

## recommendation

Action: pass.

1. No row fails: P1 to P6 pass on the quotes above.

## manifest

```json
{
  "item": "INIT-MK47APP-002",
  "round": 1,
  "sources": [
    {
      "artifact": "plan",
      "repo": "mk47app/mk47app-design",
      "path": "docs/plan/INIT-MK47APP-002.md",
      "commit": "f4cb53478ec17b314ed262beba6d0467932075e3",
      "status": "unsigned"
    },
    {
      "artifact": "solution",
      "repo": "mk47app/mk47app-design",
      "path": "docs/solution/INIT-MK47APP-002.md",
      "commit": "650a00a72bcbde59b85066c8a7cf5f96b482742d",
      "status": "signed"
    },
    {
      "artifact": "work-manifest",
      "repo": "mk47app/mk47app-api",
      "path": "docs/spec/INIT-MK47APP-002/manifest.yaml",
      "commit": "d82ad9c4d4d6014a825d356117c466f3169cca94",
      "status": "signed"
    },
    {
      "artifact": "work-manifest",
      "repo": "mk47app/mk47app-console",
      "path": "docs/spec/INIT-MK47APP-002/manifest.yaml",
      "commit": "ecae08beef6761b4a16184fb111c8d54667e06ce",
      "status": "signed"
    }
  ],
  "callouts": [
    {
      "source": "plan",
      "ref": "ASM-29",
      "what": "the plan closes ASM-29 as confirmed and observed, but its first half (the console sends Content-Type application/json) is only required by CTR-01's openapi.yaml; a search of the console's signed spec, work manifest and test cases finds no mention of the header",
      "effect": "the console's own waves can pass without the header, and every sign-in and attempt would then be refused by mk47app-api; the builder of TSK-W1-03 and TSK-W2-01 should set it and the stand-in should refuse a request without it, or it shows only in checks against a running mk47app-api"
    },
    {
      "source": "work-manifest",
      "what": "mk47app-api W2 cannot be tested until a person supplies a PostgreSQL 16 image and a throwaway database (its spec, waves; make test fails without TEST_DATABASE_URL); the plan names a database only for the verify run and the trial",
      "effect": "mk47app-api W2 stops at its first task if this is not ready when W1 ends"
    },
    {
      "source": "work-manifest",
      "what": "mk47app-api's spec (SDC-08) has a person run the store tests again on the migrated database before the trial, and mk47app-console's spec says CI does not run its scripts until a person adds them to .github/; the plan mentions neither",
      "effect": "two steps for a person are missing from the plan's list; no wave's order changes"
    },
    {
      "source": "plan",
      "what": "the critical path rests on 8 tasks against 7, and mk47app-api's chain also holds a run by a person before its integrate gate, which mk47app-console's final merge waits for",
      "effect": "mk47app-api can as easily be the chain that sets the finish; a slip in either should be treated as critical"
    },
    {
      "source": "plan",
      "what": "the plan is not signed yet: it was read from this lane's branch",
      "effect": "this review holds for the commit read only"
    },
    {
      "source": "judge",
      "what": "the launch brief was the fixed one, but the runtime also put in context the bot team's rules file, the user's global instructions and memory index, the reviewer role's instructions and earlier messages of the user to the coordinator session",
      "effect": "they are outside the read scope; none describes this plan or its author's reasons, and no verdict rests on them"
    }
  ],
  "judge": {
    "mode": "sub-agent",
    "brief": "Run /review-plan INIT-MK47APP-002 in the repo at /home/manojkumar/projects/mk47app/mk47app-design. Read only the files your read scope allows; you have no other context.",
    "at": "/home/manojkumar/projects/mk47app/mk47app-design"
  },
  "rows": [
    {
      "id": "P1",
      "verdict": "PASS",
      "quote": "| 4 | mk47app-console W2 | offer route, attempt rules, offer screen, recording browser checks | CTR-01 version 1, its own W1 | the signed contract | nothing |"
    },
    {
      "id": "P2",
      "verdict": "PASS",
      "quote": "No library is needed by either repo, so no wave waits for another repo's code to be built."
    },
    {
      "id": "P3",
      "verdict": "PASS",
      "quote": "No wave switches anything on, so no wave waits for another to be live."
    },
    {
      "id": "P4",
      "verdict": "PASS",
      "quote": "Rows 1 and 2 start together, and each repo goes on to its second wave without waiting for the other repo."
    },
    {
      "id": "P5",
      "verdict": "PASS",
      "quote": "ACT-16 passes against the stand-in"
    },
    {
      "id": "P6",
      "verdict": "PASS",
      "quote": "No repo is still specifying."
    }
  ],
  "critical_path": [
    "mk47app-console W1",
    "mk47app-console W2"
  ],
  "read": [
    "docs/plan/INIT-MK47APP-002.md",
    "docs/solution/INIT-MK47APP-002.md",
    "docs/impact/INIT-MK47APP-002.md",
    "../mk47app-api/docs/spec/INIT-MK47APP-002/manifest.yaml",
    "../mk47app-api/docs/spec/INIT-MK47APP-002/spec.md",
    "../mk47app-api/contracts/INIT-MK47APP-002-CTR-01/v1/contract.md",
    "../mk47app-api/contracts/INIT-MK47APP-002-CTR-01/v1/openapi.yaml",
    "../mk47app-console/docs/spec/INIT-MK47APP-002/manifest.yaml",
    "../mk47app-console/docs/spec/INIT-MK47APP-002/spec.md",
    "../mk47app-console/docs/spec/INIT-MK47APP-002/test-cases.md",
    ".claude/skills/review-plan/SKILL.md",
    ".claude/skills/review-plan/references/plan-review-schema.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/judge-context.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/escalation.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/code-access.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "recommend": {
    "action": "pass",
    "reasons": [
      {
        "id": "1",
        "text": "no row fails: P1 to P6 pass on their quotes",
        "rows": [
          "P1",
          "P2",
          "P3",
          "P4",
          "P5",
          "P6"
        ]
      }
    ]
  },
  "handoff": {
    "stage": "review-plan",
    "outcome": "pass",
    "forge": {
      "title": "plan: INIT-MK47APP-002",
      "body-from": "docs/plan/INIT-MK47APP-002.md",
      "comment-from": "docs/plan/INIT-MK47APP-002-review.md",
      "includable": [
        "docs/plan/"
      ]
    }
  }
}
```
