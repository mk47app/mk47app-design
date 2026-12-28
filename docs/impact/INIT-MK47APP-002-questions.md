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
model: claude-sonnet-5-6
on-behalf-of: kmanoj845
---

# Questions — impact

## Q1 — Does mk47app-console change? · round 1, 1 of 2

- question: Is mk47app-console in, as the place where the local operator records an offer (requirement REQ-01, a complete offer is recorded)?
- scenario: The local operator states an offer part by part, and the signed PRD names no app for it. mk47app-console holds no product code, so there is no use site for the map to cite and only the owner can put the repo in or out.
- example: The local operator records offers in mk47app-console; mk47app-shopper and mk47app-web do not change for this item.
- recommendation: A — The catalogue names the console as the operator's app, and the other two are described for shoppers, who see nothing in this item.
- rests-on: the catalogue describes mk47app-console as the operator and admin web console [observed: mk47app-meta/.prayog/service-catalog-mk47app.yaml]; mk47app-console has no product code on develop, only docs placeholders and repo setup files [observed: git ls-tree of mk47app-console at 36763b9]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | in. The operator records the offer in mk47app-console. | Matches the catalogue: the operator and admin web console. | A web console may be awkward for an operator working at a shop from a phone. |
| **B** | out. The operator records the offer in mk47app-shopper, which becomes in instead. | A phone app suits work done at the shop. | The catalogue gives that app to shoppers, so one app would serve two roles. |
| **C** | out. The operator records the offer in mk47app-web, which becomes in instead. | The installable web app works on a phone without an Android build. | The catalogue gives that site to shared deal pages, feed and coupons, all shopper-facing. |

- raiser: tech-lead
- blocks: true
- kind: impact
- answer: A. mk47app-console is in: the local operator records offers there. mk47app-shopper and mk47app-web are not where the operator records an offer, and this answer gives neither a reason to change for this item. Source: mk47app-meta/product-foundation/vision.md line 47 (launch order: internal web console for the local operator and platform admin); the service catalogue agrees. Limit: no source says on what device the operator records offers and no operator has been interviewed, so treat that as an assumption. This does not decide mk47app-api.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: PDC-05

## Q2 — Does mk47app-api change? · round 1, 2 of 2

- question: Is mk47app-api in, as the place where a recorded offer is kept, with the agreement confirmation, who recorded it and when?
- scenario: The operator records offers in mk47app-console (Q1), and the signed PRD leaves it to this map which services hold the record. mk47app-api holds no product code, so there is no use site to cite and only the owner can put the repo in or out.
- example: mk47app-api keeps each offer with its agreement confirmation, who and when; mk47app-console records it by calling mk47app-api.
- recommendation: A — The catalogue names mk47app-api as the backend and the console's rules describe a portal that calls upstream services. Keeping offers in the console would have to be undone when other surfaces need them.
- rests-on: the catalogue describes mk47app-api as the backend for the programme, naming video intake, coupon claim and redemption but not offers [observed: mk47app-meta/.prayog/service-catalog-mk47app.yaml]; the console's rules describe a backend-for-frontend portal whose server routes call upstream services [observed: mk47app-console/constitution/nextjs-app-router-stack.mdc line 13]; mk47app-api has no product code on develop, only docs placeholders and repo setup files [observed: git ls-tree of mk47app-api at 5c5c842]
- options:

| option | text | pros | cons |
|---|---|---|---|
| **A** | in. mk47app-api checks and keeps the offer, and mk47app-console calls it. | One backend holds the offers that later items will show, claim and redeem. | Two repos change, with a call between them to agree, inside the 2 week budget. |
| **B** | out. mk47app-console checks and keeps the offer itself, and mk47app-api does not change. | One repo changes and there is no call to agree between services. | The offers sit behind the operator console, so shopper surfaces would later need them moved or served from it. |

- raiser: tech-lead
- blocks: true
- kind: impact
- answer: A. mk47app-api is in: it checks and keeps each recorded offer, with the shop's agreement confirmation, who recorded it and when. mk47app-console records an offer by calling mk47app-api, and does not keep offers itself. Sources: the signed PRD line 156 leaves which services hold the record to this map; the intake line 39 says showing the offer, claiming a coupon and redemption come next, and the service catalogue line 16 makes mk47app-api the backend for coupon claim and redemption. Limit: no source names mk47app-api as the home of offers; this is a judgement from those lines.
- answered-by: acting
- round: 1
- applies-to: 1
- targets: PDC-07
