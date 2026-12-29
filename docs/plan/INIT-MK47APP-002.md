---
contract-version: "3"
skill: plan-build
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-design
role: tech-lead
lane: plan
act: author
actor: claude-code
actor-type: agent
on-behalf-of: kmanoj845
contributors: none
model: claude-sonnet-5-6
---

# Build plan — INIT-MK47APP-002: Operator creates an offer for a shop

## summary

Both repos are covered and none is waiting. mk47app-api and mk47app-console start at once against the signed contract CTR-01 (recording an offer), and no wave of one waits for the other to be built. No wave switches anything on for users. The one cross-repo rule is the order of the final merge: mk47app-api reaches its integration branch first, then mk47app-console. The two are then tried together with the test operator and the test shop, including an attempt held back past its latest time with the two clocks set apart, which must not be kept. The critical path is named as the two waves of mk47app-console; neither repo's waves are sized, so this rests on task count only (8 tasks against 7).

## order

| # | Wave | Builds | Needs | Starts on | Switches on |
|---|---|---|---|---|---|
| 1 | mk47app-api W1 | service set-up, settings and start-up refusals, sign-in and token check | none | its signed spec | nothing |
| 2 | mk47app-console W1 | application set-up, server session and timer, sign-in route and screen, browser checks against a stand-in | CTR-01 version 1 | the signed contract | nothing |
| 3 | mk47app-api W2 | offer store, recording route and its refusals, latest time and one record per attempt, verify script; provides CTR-01 version 1 | its own W1 | its signed spec | nothing |
| 4 | mk47app-console W2 | offer route, attempt rules, offer screen, recording browser checks | CTR-01 version 1, its own W1 | the signed contract | nothing |

The row number is a reading order. Rows 1 and 2 start together, and each repo goes on to its second wave without waiting for the other repo.

## waits

- No library is needed by either repo, so no wave waits for another repo's code to be built.
- No wave switches anything on, so no wave waits for another to be live. The signed solution's rollout says that nothing is switched or deployed.
- Final merge: the rollout says mk47app-api merges first, then mk47app-console. This plan reads that as the merge of each repo's finished work into its integration branch (the integrate gate), because task pull requests go into the item's feature branch and reach no one else. It holds back no wave's build. No wave field carries it, so the plan check does not enforce it.
- Inside mk47app-api: the signed work manifest asks for a person to run the verify script of W2 on a running trial service and record the result before mk47app-api's integrate gate. mk47app-console's final merge therefore also waits for that run.

## waiting

No repo is still specifying.

## callouts

- No one is named to set up the test operator, and the preloaded test shop has no stated name. Until the operator and shop are set up, the trial of the two together cannot record an offer.
- The verify run of mk47app-api W2 and the trial need a running service with its database, the migration applied by a person, and a signing key. The rollout deploys nothing, and no paper names who runs them.
- ASM-29 (what mk47app-console sends) is closed on signed papers, not on code, because mk47app-console has none. The contract's openapi.yaml gives both request bodies as application/json, and the console's spec makes that contract the authority and passes only the contract's fields. The console's spec says "Bodies are JSON" and does not name the Content-Type header, and no exit criterion in its work manifest asks for it. mk47app-api refuses a request whose Content-Type is missing or wrong, so a console built without the header would be refused at sign-in and on every attempt; the checks against a running mk47app-api and the trial would show it.
- The estimate is left out: mk47app-api gives one week for the repo, mk47app-console gives none, and neither sizes a wave.
- Requirement REQ-05 (a failed attempt leaves nothing recorded) is not met when an offer is kept in time and the reply does not reach the operator's screen. The owner accepted this miss for this item.
- This run had the bot team's rules file, CLAUDE.md in the folder above the repos, and messages from the coordinator session in context. They are outside the read scope and so are not in the read list.

## manifest

```json
{
  "item": "INIT-MK47APP-002",
  "sources": [
    {"artifact": "solution", "repo": "mk47app/mk47app-design", "path": "docs/solution/INIT-MK47APP-002.md", "commit": "650a00a72bcbde59b85066c8a7cf5f96b482742d", "status": "signed"},
    {"artifact": "work-manifest", "repo": "mk47app/mk47app-api", "path": "docs/spec/INIT-MK47APP-002/manifest.yaml", "commit": "d82ad9c4d4d6014a825d356117c466f3169cca94", "status": "signed"},
    {"artifact": "work-manifest", "repo": "mk47app/mk47app-console", "path": "docs/spec/INIT-MK47APP-002/manifest.yaml", "commit": "ecae08beef6761b4a16184fb111c8d54667e06ce", "status": "signed"},
    {"artifact": "contract", "repo": "mk47app/mk47app-api", "path": "contracts/INIT-MK47APP-002-CTR-01/v1/contract.md", "commit": "d82ad9c4d4d6014a825d356117c466f3169cca94", "status": "signed"},
    {"artifact": "impact", "repo": "mk47app/mk47app-design", "path": "docs/impact/INIT-MK47APP-002.md", "commit": "650a00a72bcbde59b85066c8a7cf5f96b482742d", "status": "signed"}
  ],
  "callouts": [
    {"source": "solution", "what": "no one is named to set up the test operator, and the preloaded test shop has no stated name", "effect": "until both are set up, the trial of the two repos together cannot record an offer"},
    {"source": "work-manifest", "what": "the verify run of mk47app-api W2 and the trial need a running service, a database, the migration applied by a person and a signing key, and no paper names who runs them", "effect": "mk47app-api's integrate gate, and so mk47app-console's final merge, waits for a person to run it"},
    {"source": "assumption", "ref": "ASM-29", "what": "closed on the signed contract and the console's spec, not on code; the console's spec does not name the Content-Type header and no exit criterion asks for it", "effect": "a console built without the header is refused at sign-in and on every attempt, which the checks against a running mk47app-api or the trial would show"},
    {"source": "work-manifest", "what": "mk47app-console gives no estimate and neither repo sizes a wave", "effect": "the plan publishes no estimate, and the critical path rests on task count only"},
    {"source": "solution", "what": "requirement REQ-05 is not met when an offer is kept in time and the reply does not reach the operator's screen; the owner accepted this miss for this item", "effect": "the trial can show an offer recorded that the operator was told was not"},
    {"source": "author", "what": "this run had the bot team's rules file, CLAUDE.md in the folder above the repos, and messages from the coordinator session in context", "effect": "they are outside the read scope and so are not in the read list; no content of this paper rests on them"}
  ],
  "covers": ["mk47app-api", "mk47app-console"],
  "waiting": [],
  "order": [
    {"repo": "mk47app-api", "wave": 1},
    {"repo": "mk47app-console", "wave": 1},
    {"repo": "mk47app-api", "wave": 2},
    {"repo": "mk47app-console", "wave": 2}
  ],
  "critical_path": ["mk47app-console W1", "mk47app-console W2"],
  "assumptions": [
    {
      "id": "ASM-29",
      "assumption": "mk47app-console sends Content-Type application/json and no field CTR-01 does not name",
      "kind": "code",
      "evidence": "observed",
      "kills_shape": false,
      "confirm_by": {"who": "tech-lead", "stage": "plan"},
      "status": "confirmed",
      "status_note": "Checked by the tech-lead agent in this run against signed papers, not code, which does not exist yet: CTR-01 openapi.yaml gives both request bodies as application/json; mk47app-console spec, interfaces, makes CTR-01 the authority, says bodies are JSON and says the record route passes only the contract's fields",
      "if_false": "a request from the console is refused as invalid, or a field it sends is silently ignored"
    }
  ],
  "read": [
    ".claude/skills/plan-build/SKILL.md",
    ".claude/skills/plan-build/references/plan-schema.md",
    "docs/solution/INIT-MK47APP-002.md",
    "docs/impact/INIT-MK47APP-002.md",
    "../mk47app-api/docs/spec/INIT-MK47APP-002/manifest.yaml",
    "../mk47app-api/docs/spec/INIT-MK47APP-002/spec.md",
    "../mk47app-api/contracts/INIT-MK47APP-002-CTR-01/v1/contract.md",
    "../mk47app-api/contracts/INIT-MK47APP-002-CTR-01/v1/openapi.yaml",
    "../mk47app-console/docs/spec/INIT-MK47APP-002/manifest.yaml",
    "../mk47app-console/docs/spec/INIT-MK47APP-002/spec.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/code-access.md",
    "prayog-skills/references/stop.md",
    "prayog-skills/references/prompt-architecture.md",
    "prayog-skills/references/judge-context.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "handoff": {"stage": "plan-build", "outcome": "pass"}
}
```
