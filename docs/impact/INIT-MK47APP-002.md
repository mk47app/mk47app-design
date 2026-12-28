---
contract-version: "3"
skill: map-impact
skill-version: 3.0.0-rc.9.2
kind: initiative
repo: mk47app/mk47app-design
role: tech-lead
lane: solution
act: author
actor: claude-code
actor-type: agent
on-behalf-of: kmanoj845
contributors: none
model: claude-sonnet-5-6
---

# Impact map — INIT-MK47APP-002: Operator creates an offer for a shop

## summary

Of the four app repos, two are in (mk47app-console and mk47app-api), none is maybe and two are out (mk47app-web and mk47app-shopper). The links that carry the change are a call from the console to the API to record an offer, and the offer record the API keeps. None of the four repos holds product code, so neither in row has a use site to cite. Both rest on recorded answers (Q1 and Q2), first given by someone acting and then confirmed by the owner when the solution's decisions were resolved (Q1 and Q2 there).

## graph

These links are to be built. No line of code holds any of them today.

| Changed element | Repo | Link | Settled by |
|---|---|---|---|
| Record an offer (REQ-01 to REQ-09, REQ-11) | mk47app-console calls mk47app-api | call | Q1, Q2 |
| Offer record with the agreement confirmation, who and when (REQ-01, REQ-05, REQ-06, REQ-09) | mk47app-api keeps it | data | Q2 |

## repos

### mk47app-console — in

- why: the local operator records offers there (REQ-01, Q1).
- link: call.
- evidence: none. The repo holds no product code at 36763b9, so there is no use site. The verdict is the answer to Q1.

### mk47app-api — in

- why: it checks and keeps each recorded offer (REQ-01, REQ-05, REQ-09, Q2).
- link: data, and it serves the console's call.
- evidence: none. The repo holds no product code at 5c5c842, so there is no use site. The verdict is the answer to Q2.

### mk47app-web — out

- why: the operator does not record an offer there (Q1), and no recorded offer is shown to anyone (REQ-10).
- searched: offer, coupon, redemption, redeem, shop. No match at 6199c03, harness files excluded.

### mk47app-shopper — out

- why: the operator does not record an offer there (Q1), and shoppers see nothing in this item (REQ-10).
- searched: offer, coupon, redemption, redeem, shop. No match at b878745, harness files excluded.

## callouts

- The four app repos hold no product code, so no verdict is shown by code.
- mk47app-console has no product code: its in verdict rests on Q1 alone.
- mk47app-api has no product code: its in verdict rests on Q2 alone.
- Q1 and Q2 were first answered by someone acting. The owner then confirmed both when the solution's decisions were resolved (Q1: "A", in; Q2: "yes, A mk47app-api keeps the offers"); the impact questions log still shows the acting answers.
- No source names mk47app-api as the home of offers. The acting answer to Q2 was a judgement from the PRD, the intake and the service catalogue, and the owner confirmed it.
- No source says on what device the operator records offers, and no operator has been interviewed (ASM-16, an accepted risk).

## manifest

```json
{
  "item": "INIT-MK47APP-002",
  "sources": [
    {"artifact": "prd", "repo": "mk47app/mk47app-meta", "path": "docs/prd/INIT-MK47APP-002.md", "commit": "fafcc55302955ca25a6f3ae30084f20f0962225c", "status": "signed"}
  ],
  "callouts": [
    {"source": "code", "what": "the four app repos hold no product code", "effect": "no verdict is shown by code, and the in rows cite no use site"},
    {"source": "code", "what": "mk47app-console has no product code", "effect": "its in verdict comes from the answer to Q1, with no use site"},
    {"source": "code", "what": "mk47app-api has no product code", "effect": "its in verdict comes from the answer to Q2, with no use site"},
    {"source": "questions", "what": "Q1 and Q2 were first answered by someone acting, and the impact questions log still shows those answers", "effect": "none on the verdicts: the owner confirmed both when the solution's decisions were resolved (Q1 and Q2 there)"},
    {"source": "questions", "what": "no source names mk47app-api as the home of offers", "effect": "Q2 rests on a judgement, which the owner confirmed"},
    {"source": "assumption", "ref": "ASM-16", "what": "nobody has checked that the operator can record offers in a web console", "effect": "if false, a phone surface is needed and the out rows change"}
  ],
  "code_access": ["workspace"],
  "read": [
    "../mk47app-meta/docs/prd/INIT-MK47APP-002.md",
    "../mk47app-meta/.prayog/programme.json",
    "../mk47app-meta/.prayog/service-catalog-mk47app.yaml",
    "../mk47app-meta/product-foundation/vision.md",
    "../mk47app-meta/docs/intake/INIT-MK47APP-002.md",
    "../mk47app-console/constitution/nextjs-app-router-stack.mdc",
    "docs/impact/INIT-MK47APP-002-questions.md",
    "docs/solution/INIT-MK47APP-002-decisions.md",
    ".claude/skills/map-impact/SKILL.md",
    ".claude/skills/map-impact/references/impact-schema.md",
    "prayog-skills/references/next-step.md",
    "prayog-skills/references/code-access.md",
    "prayog-skills/references/sources.md",
    "prayog-skills/references/assumptions.md",
    "prayog-skills/references/manifest-core.md",
    "prayog-skills/references/question-message.md",
    "prayog-skills/delivery-contract.yaml"
  ],
  "repos": [
    {"repo": "mk47app-console", "verdict": "in", "why": "REQ-01: the local operator records offers there (Q1)", "link": "call", "evidence": [], "q": "Q1"},
    {"repo": "mk47app-api", "verdict": "in", "why": "REQ-01, REQ-05, REQ-09: it checks and keeps each recorded offer (Q2)", "link": "data", "evidence": [], "q": "Q2"},
    {"repo": "mk47app-web", "verdict": "out", "why": "the operator does not record an offer there, and no offer is shown (REQ-10)", "searched": ["offer", "coupon", "redemption", "redeem", "shop"]},
    {"repo": "mk47app-shopper", "verdict": "out", "why": "the operator does not record an offer there, and shoppers see nothing (REQ-10)", "searched": ["offer", "coupon", "redemption", "redeem", "shop"]}
  ],
  "assumptions": [
    {"id": "ASM-16", "assumption": "the local operator can record offers in a web console where they work", "kind": "bet", "evidence": "assumed", "kills_shape": false, "confirm_by": {"who": "PM", "stage": "release"}, "status": "accepted-risk", "status_note": "Carried as an assumption by the acting answer to Q1, which the owner confirmed; no operator has been interviewed", "if_false": "a phone surface is needed and mk47app-web or mk47app-shopper comes in", "shown_false_by": "the operator cannot record an offer in the console from where they meet the shop"}
  ],
  "catalog": {"mk47app-api": "ac976416765c", "mk47app-console": "7a4c5a2329b3", "mk47app-shopper": "e557ea8dba13", "mk47app-web": "f7b767a30e8f"},
  "handoff": {"stage": "map-impact", "outcome": "pass"}
}
```
