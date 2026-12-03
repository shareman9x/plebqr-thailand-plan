# PlebQR discovery plan for Thailand

Prepared 3 December 2026. Every number below is either measured on plebqr.com's own usage
panel or quoted from the source named next to it. Nothing is estimated without a label.

---

## 1. Baseline, read on 3 December 2026

From the usage-statistics panel on plebqr.com (all time):

| Metric | Value |
| --- | --- |
| Payments | 2,990 |
| Volume | 1,981,435.25 THB |
| Success rate | 78% |
| Time to payment | 204 seconds |

Two things follow from those four numbers.

**Ticket size is small.** 1,981,435 / 2,990 ≈ 663 THB per payment. Growth cannot come
from raising the average payment — nobody prompting a 100,000 THB sofa over PromptPay on
a Sunday. It comes from repeat use: the same Bitcoin holder paying the same merchant
weekly, and the same Thai local accepting offers weekly. The plan below is built around
frequency, not ticket size.

**The funnel is already instrumented.** The panel tracks payments, volume, success rate,
time to accept, time from accept to payment and cancellations. Growth work has a
scoreboard, so the plan is judged on those numbers and not on reach or impressions.

---

## 2. Two audiences, and why they live in different places

PlebQR matches two strangers: someone with a PromptPay QR to pay, and someone with sats
to pay it with. Almost everything that has gone wrong with p2p promotion in other
countries comes from treating this as one audience.

**Side A — "Earn" (the Thai baht side).** Someone with a Thai bank account and a banking
app. They scan QR codes daily already. What PlebQR offers them is a spread for scanning
one more QR on someone else's behalf, and bitcoin without an exchange account, without
KYC, without a bank account in some cases.

Relevant background: PromptPay had 82.9 million registered IDs as of 31 May 2026
(National ITMX figures as reported by tisland.travel), and 2.53 billion transactions
worth THB 4.37 trillion in August 2026 (NITMX data reported by theadds.co). Cash fell
from 68% of spending in 2019 to 30% in 2025 (Nation Thailand). Side A is already fluent
in QR scanning — the behaviour exists, we only redirect it.

Also relevant, and it sharpens the appeal: Thailand's SEC counted 3.19 million accounts
across seven licensed exchanges and fourteen brokers as of October 2026, and foreign
platforms — Bybit, OKX, CoinEx, XT.com and 1000X — have been blocked in Thailand since
28 June 2025 (SEC register reviewed by spindepth.com, November 2026). People who want
bitcoin without an exchange account are not a niche here.

**Side B — "Pay" (the bitcoin side).** Expats, tourists, digital nomads in Bangkok and
Chiang Mai, remote workers paid in sats, and Thai holders who already have sats and no
use for a bank card. They are disproportionately on nostr and in bitcoin meetups, not in
Thai crypto Facebook groups.

The two sides overlap in exactly one place: PromptPay merchant queues.

---

## 3. Channel inventory, named and reachable

**Thai Facebook groups** (found on 3 December 2026, all public, Thai-language, the crowd
that actually holds Thai exchange accounts):

- Bitcoin Thailand Community — `facebook.com/groups/bitcointhailandcommunity/`
- Bitcoin Thai Community — `facebook.com/groups/435434921238337/`
- Bitcoin Cryptocurrency Thailand — `facebook.com/groups/201835940355277/` (open, English OK)
- Bitcoin and Crypto Currencies in Thailand — `facebook.com/groups/bitcoincryptocurrenciesinthailand/`
- Bitcoin Crypto Thailand (พูดคุย ข่าวสาร คริปโต บิทคอยน์) — `facebook.com/groups/2888156448170853/`
- Crypto Thailand Group — `facebook.com/groups/248380137066553/`

Group rules vary on advertising. Step one is contacting admins, one message per group, no
spamming; a group that says no is crossed off the list for the quarter.

**Bitcoin-native channels**, where side B already is:

- nostr — PlebQR's own testimonials on the site come from Calle (Cashu and Bitchat
  developer), nolim1t, and the Fedi team. A nostr-native launch post costs nothing and
  reaches the exact crowd.
- Matrix room `@plebqr:matrix.org`, already listed on the site footer — the room that
  already exists and nobody promotes.
- Stacker News — item 835356 ("Kinda interesting Thai fiat to Bitcoin P2P bridge - PlebQR
  mobile app") has a live discussion, including a real defect: merchant QR timeouts that
  do not match the order timeout, so the QR expires while the PlebQR order is still open.
  Answering that thread with the fix is the cheapest credibility available.
- Human Rights Foundation endorsement and the Bitcoin Learning Center (Jimmy Kostro) are
  already on the site; both have channels worth asking for a shoutout, and both answer
  email.

**Physical places**, where both sides meet:

- Chiang Mai and Bangkok bitcoin meetups. PlebQR's own use case is written for this: the
  testimonial from Jordi Llonch Esteve (Head of Growth at Satlantis) is about arriving in
  Chiang Mai and needing THB. Two meetups, each with a small sats budget for first trades,
  put a human face on the product.
- Expat and digital-nomad Facebook groups for Bangkok and Chiang Mai — the group that
  answers "how do I pay for street food" weekly.
- PromptPay merchant circles: the 7-Eleven, food-stall and market vendors with QR
  stickers. Approaching merchant *faces* is worth a test, but the copy has to be careful
  (see section 6).

---

## 4. What the offer is, for each side

**Side A gets a habit, not a pitch.** "You scan QR codes every day. Scan one more and
take a spread in sats." The artefact that does the work is a Thai-language explainer
plus a 60-second screen recording of a real payment — QR scan, offer, accepted, 204
seconds later the merchant is paid. People distrust the mechanism, not the idea; the
video removes the objection that a stranger has to trust a stranger.

**Side B gets permissionless spending, not savings.** "Any PromptPay QR, paid in sats,
no bank, no exchange account, no KYC." The strongest line already exists in the site's
own testimonials: it is about spending bitcoin, not buying or selling it.

**The share hook.** PlebQR is p2p, so word of mouth is the only distribution that scales
for free. Two mechanics, both cheap: a referrer bonus denominated in sats, and a
pre-filled QR poster for meetups ("scan this, pay any Thai QR with your sats").

---

## 5. The 30 / 60 / 90 plan

**Days 1–10 — assets and measurement.**

1. Thai-language explainer page + the 60-second payment recording. English stays as the
   fallback for the tourist side.
2. A set of five short vertical videos (street food, convenience store, market stall,
   taxi, coffee) — these are the verticals the 663 THB ticket actually covers.
3. Instrument the funnel on top of the existing panel: QR scanned → offer posted → offer
   accepted → settled, plus a source tag per channel so week 3 can kill what does not
   work.
4. Contact list: the six Facebook groups above, three meetup organisers, two Thai crypto
   creators who post in Thai and not just English, plus the Nostr and Matrix rooms.

**Days 11–25 — seed both sides at once.**

1. One admin-approved post per Facebook group, each in Thai, each showing the video.
2. A nostr post from the team account; the Matrix room gets a pinned how-it-works message.
3. Reply in the stacker.news thread with the QR-timeout workaround rather than a sales
   pitch.
4. Two meetups (Bangkok, Chiang Mai) with a small sats float for first trades. Ten locals
   and ten sats holders in one room seeds both sides simultaneously, which no post can do.
5. Recruit ten side-A regulars with a founding-user bonus in sats. Ten reliable earners
   make the "Pay" side's wait time fall, and wait time is the churn point.

**Days 26–45 — double down, publish the scoreboard.**

1. Keep only the channels that produced settled trades, measured with the source tags.
2. Pay Thai crypto creators for the one format that worked organically. Paid reach on
   the wrong group is how p2p budgets die, so nothing paid runs before week 3.
3. Publish a weekly public dashboard: payments, volume, success rate, time to payment,
   top locations. PlebQR already has the numbers; publishing them is the trust asset that
   a stranger matching with a stranger needs.

---

## 6. Budget, for the 0.5–1.5 XMR range

| Line | Share | What it buys |
| --- | --- | --- |
| Thai creators | 40% | Two or three Thai-language posts from accounts whose audience holds Thai exchange accounts |
| Meetups and onboarding | 25% | Space, first-trade sats floats, printed QR posters |
| Assets | 20% | Thai translation, the five vertical videos, poster artwork |
| Test spend | 15% | Boost the single best organic post once, after week 3 |

Nothing in the plan requires spending money before the free channels have produced a
measurable wave. If they do not, boost budget does not fix that, and it is better to
know in week 3.

---

## 7. Risks, and how the plan handles them

**Trust between strangers.** Two people who have never met are matching. The plan
publishes the dispute rules and the settlement stats (78% success, 204 seconds) instead
of hiding them.

**QR timeout mismatch.** A defect already reported on Stacker News: merchant QR codes
time out while the PlebQR order is still open, so the payment goes nowhere and both sides
blame each other. The plan ships a copy line asking merchants to set a longer QR timeout,
and a support macro that explains the timeout rather than the fraud.

**Regulatory framing.** Thailand licenses exchanges and brokers through the SEC register,
and foreign platforms have been blocked since June 2025. So every piece of copy in this
plan is written as person-to-person — "spend your bitcoin at any PromptPay QR" — never as
a payment service, a remittance channel, or an exchange. Merchants are not told to accept
bitcoin as payment, because that is not what is being built. A short note tells users
their own tax treatment of the Earn spread is their responsibility.

**Bot-side fraud.** Sats-baiting offers. Mitigation is the earning history shown on a
profile, a cap on unverified new accounts, and a published list of known scam patterns
updated weekly.

---

## 8. What I need from you

1. City order: Bangkok first, Chiang Mai first, or both together.
2. Thai-only copy, or bilingual with English for the tourist side.
3. A read-only export of the usage panel for the last 12 months, so weekly reporting
   starts from a verified baseline rather than from four all-time numbers.
4. One test account on each side, so I can run the flow end to end before recording the
  video.
5. Whether a referrer bonus can be funded from the product side or has to come out of the
  budget above.

---

*Sources: plebqr.com usage statistics (all-time panel, read 3 December 2026); National ITMX
PromptPay registration figures as reported by tisland.travel (31 May 2026) and
transaction and ID figures for August 2026 reported by theadds.co; Thai SEC digital asset
business register as reviewed by spindepth.com (November 2026); stacker.news item 835356;
testimonials published on plebqr.com.*