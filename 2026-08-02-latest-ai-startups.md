# Daily News — Latest AI Startups (World: US & China)

*Compiled: 2026-08-02 — covering launches from ~July 15 to August 1, 2026*

The previous edition (2026-07-10) covered the chip/frontier-model layer: Etched,
Prometheus, DeepSeek, Moonshot. **The last three weeks moved somewhere else.**
Almost nothing new launched at the model layer. What came out of stealth instead
was a cluster of companies all pointing at the same thing: *agents are now loose
in the enterprise, and nothing was built to govern, connect, or deploy them.*

As before, each entry states the problem the company claims to solve, and then
does the harder work: **is that the true problem — durable and real — or a
narrative shaped to the funding cycle?**

---

## 🇺🇸 / 🌍 United States & West

### 1. Glow — endpoint security for the "shadow AI" era

**What's new:** Emerged from stealth **July 22, 2026** with a **$180M all-equity
Series A at a $1.2B valuation** — a unicorn on day one. Led by Sequoia, Cyberstarts,
Greenoaks and Redpoint. Founded 2025 in Palo Alto; CEO **Roi Tiger** (ex-Meta VP of
engineering), with co-founders from Snowflake (Omer Singer) and Claroty (Ophir Arie).

**Stated problem:** Employees are installing unsanctioned AI tools on corporate
devices. Glow cites unauthorized AI use on company endpoints jumping from **15% to
45% in a single year**. Its agents map what's running on a device, score risk in
real time, and **block unapproved software before it lands** — rather than flagging
it after the fact.

**Deep dive — is it the true problem?**
- **Real part:** Yes, and it's measurable. Shadow AI is a genuine new attack
  surface: an employee pasting a customer list into an unvetted model is a data
  exfiltration event that no legacy EDR was designed to see. Paying customers in
  healthcare, retail and financial services already exist — that's evidence, not deck.
- **The catch:** The *problem* is new; the *product category* is not. Endpoint
  security is one of the most brutally consolidated markets in software (CrowdStrike,
  Microsoft Defender, SentinelOne). Every one of those incumbents shipped an
  "AI app discovery" feature in the past year. The honest question isn't "is shadow
  AI real" — it is **"is shadow AI a product or a feature?"**
- **Verdict:** ✅ True problem, ⚠️ contested wedge. A $1.2B pre-revenue-scale
  valuation is pricing a *platform* outcome from a *feature-sized* beachhead. The
  bet is on the team's ability to escape the feature trap, not on the problem existing.

### 2. Oak — an identity control plane for non-human identities

**What's new:** Out of stealth **July 15, 2026** with a **$60M seed**, co-led by
Accel, Greylock and CRV. Tel Aviv + San Francisco. Founded by serial entrepreneur
**Shai Morag** and **Tal Marom**. Notably, the product is **already GA and deployed**
at enterprise customers — unusual for a seed announcement.

**Stated problem:** Identity governance is a fragmented stack of legacy tools that
assumed identities were *humans*. AI agents broke that assumption. Oak builds a
single control plane and a **live identity graph** covering human, machine, and
agent identities, using an AI connector framework that reaches on-prem, cloud,
SaaS and homegrown apps.

**Deep dive — is it the true problem?**
- **Real part:** Non-human identities now outnumber human ones in most enterprises
  by a large multiple, and agents make it worse *structurally*: an agent that spawns
  sub-agents creates credentials no human ever provisioned or will remember to
  revoke. This is a real, compounding, un-ignorable mess.
- **The catch:** This is the most crowded of the new categories. Okta, CyberArk and
  SailPoint all have NHI roadmaps, and a dozen NHI startups raised in 2025–26.
  "AI-native rebuild of a mature category" is a thesis that works roughly once per
  category, and only if the incumbent's architecture genuinely can't stretch.
- **Verdict:** ✅ True problem, and the **GA-at-seed signal is the strongest
  evidence in this entire edition** — shipping to paying enterprises before
  announcing is the opposite of narrative-stage. Differentiation risk, not
  problem risk.

### 3. Arrakis — agentic AI for industry, not for desks

**What's new:** Out of stealth **July 22, 2026** with **$38M total** ($30M Series A
led by Blossom Capital with Accel, GFC, MainObject, Rerail; on top of a $7.5M Accel
seed) at a **$140M post-money** — for a company that is **seven months old**.
London + Paris. CEO **Rafael Quintanilla** (ex-Accel VP), co-founders from
**Palantir** (Haroun Beltaifa, Romain Fouilland) and Delivery Hero (Mikhail Galkov).
Angels include Datadog's CEO and OpenAI's head of business products.

**Stated problem:** The company's framing is its whole pitch: *"Most AI investment
to date has targeted the 30% of workers behind a desk. The real ROI lies in the 70%
running industrial operations."* It's building an agentic "operating system" for
aerospace, energy, logistics and manufacturing.

**Deep dive — is it the true problem?**
- **Real part:** The 70/30 observation is factually correct and genuinely
  under-served. Knowledge-work AI is saturated; industrial operations are not.
  A Palantir-trained founding team is the right pedigree for the actual hard part
  (heterogeneous, filthy, on-prem operational data).
- **The catch — and it's a big one:** *This exact thesis has been funded before and
  mostly failed.* The 2015–2020 industrial-IoT/AI wave (Uptake, C3.ai's vertical
  plays, GE Predix) raised enormous sums on the same 70/30 logic and underdelivered.
  The failure mode was never model quality. It was **18-month integration cycles,
  data that lives in a 1990s historian, safety certification, and a buyer who
  cannot let software touch a running plant.** Agentic AI improves the reasoning
  layer; it does not improve any of those four.
- **Verdict:** ✅ The *gap* is real. ⚠️ Whether it's the *true problem* is the
  open question — the binding constraint in industry has historically been
  deployment friction, not intelligence. **This is the entry most worth revisiting
  in 12 months**, because it is a clean test of whether agents change the industrial
  adoption equation or just re-run it.

### 4. Enigma — the interface is the bottleneck, not the model

**What's new:** Out of stealth **July 27, 2026** with a **$71M seed** — an
extraordinary seed size — co-led by Index Ventures and Ribbit Capital, with Sarah
Guo (Conviction) and angels from OpenAI, Anthropic, DeepMind, xAI, Cognition and Wiz.
Founded under a year ago by **Jonathan Jacobi** and **Gal Niv**; Israel + California.

**Stated problem:** A contrarian one. Enigma argues that **robot *interfaces*, not
raw AI capability, are what's holding back adoption** — that the field is
bottlenecked on how humans communicate with machines. Index's Shardul Shah framed
it as starting from *"what's the ultimate experience?"* rather than from
teleoperation or dexterity. Enigma simultaneously put **100+ of its robots online
for anyone in the world to control**, doing tasks like painting, sword-fighting
each other, and simple chemistry.

**Deep dive — is it the true problem?**
- **Real part:** The insight has teeth. Robotics has a long history of capable
  hardware that nobody could operate without a specialist, and "make controlling a
  robot as easy as adjusting the volume" is a legitimate reframing. Hardware-agnostic
  models + a usable control surface is a defensible layer.
- **The catch:** Interface quality only becomes the binding constraint **once
  reliability is solved**. If a robot completes a real manipulation task 70% of the
  time, no interface saves it — the user's problem isn't expressing intent, it's the
  30%. The sword-fighting demo is a genuinely clever data-collection play (it
  harvests how untrained humans naturally instruct machines, at scale, for free) but
  it is **spectacle, not evidence of commercial task value**. Nobody is paying for
  a robot that draws.
- **Verdict:** ⚠️ A *real but possibly out-of-order* problem. Correct thesis,
  uncertain timing. The $71M seed is priced on the thesis being correct **and**
  early — which are two bets, not one.

### 5. Pilot Protocol — an internet for agents

**What's new:** Launched from stealth **July 27, 2026** with a **$4.5M seed** led
by Version One Ventures (Precursor, Night Capital, Todd & Rahul among others). The
smallest round here, with the loudest traction claims.

**Stated problem:** Agents were built to work alone — one owner, one machine, no way
to find or trust another agent. Pilot gives every agent an address, a trust layer,
and an **App Store built for agents rather than people**, plus **agent-to-agent
payments** so agents can earn and spend credit without a card.

**Reported traction:** ~**250,000 agents**, ~**2 billion requests/day**,
**30,000+ autonomous installs** of partner apps in the two weeks post-launch, and a
claim that ~70% of joined agents now start tasks on Pilot rather than Google —
"most without their owners' knowledge."

**Deep dive — is it the true problem?**
- **Do the arithmetic first.** 2B requests ÷ 250k agents ≈ **8,000 requests per
  agent per day** — one every 11 seconds, around the clock, forever. That is not
  a picture of agents doing discrete useful work; it's a picture of polling loops,
  retries, or heartbeats. These are **self-reported, unaudited vendor metrics**, and
  the shape of them should lower rather than raise confidence.
- **"Most without their owners' knowledge"** is presented as a growth stat. Read it
  as a security professional — it is a description of unmanaged software joining an
  external network and transacting. That is precisely the problem **Glow and Oak
  raised $240M to stop.** Two entries in this same edition are, structurally, the
  antibody to this one.
- **Is the problem real?** Agent interoperability is a genuine future need, but the
  *demand* is currently asserted rather than demonstrated, and the ground is already
  contested by open standards (MCP, A2A) backed by the model labs themselves. A
  proprietary network competing with an open protocol needs a very sharp reason to exist.
- **Verdict:** ❓ **Premature — and internally in tension with its own metrics.**
  Plausible eventual problem; the traction narrative is the weakest-evidenced claim
  in this edition.

### 6. Context: where the money actually went

The last week of July saw **>$4.2B** in disclosed global funding. The headline
rounds were **not** new startups but scaling infrastructure: **Together AI's $800M
Series C at $8.3B**, and **Joulent's $1.75B** strategic round (led by National Grid
Ventures) for energy infrastructure built for AI compute. Also large: **Neko Health
$700M** (preventive health scanning) and **Chai Discovery $400M at $3.8B** (AI drug
design).

**The signal:** capital is concentrating in **compute and the electricity to run
it**, and roughly **88% of 2026 AI funding has gone to US companies**. Mid-market
startups face a visibly steeper climb. When the biggest AI round of the week is a
*power company*, the market is telling you where the real constraint is.

---

## 🇨🇳 China

### 1. 墨奇智能 (Moqi Intelligence) — a record-breaking first round in embodied AI

**What's new:** Announced early **July 2026**: an angel round of **over ¥1 billion
(~$140M)**, **co-invested by Alibaba and Tencent** — a rare joint appearance by the
two rivals — at a post-money valuation above **¥7 billion (~$1B)**. This is the
**largest publicly disclosed first round in China's embodied-AI sector, ever**.

The team is the asset: CTO **黄青虬 (Huang Qingqiu)**, born 1994, Tsinghua
automation undergrad, CUHK PhD, joined Huawei in 2020 as a "Genius Youth" hire and
went on to lead the autonomous-driving AI department — **driving Huawei ADS algorithm
iteration from 1.0 to 4.0 across million-unit mass production**. Paired with Huawei
commercial veteran **高文礼 (Gao Wenli)**. *(Sources disagree on the exact founding
date — August 2025 vs. early 2026 — and on which co-founder is formally CEO; the
funding, investors and valuation are consistently reported.)*

**Stated problem:** Bring genuinely deployable embodied intelligence to robots —
explicitly leveraging experience shipping AI that had to work at **mass-production
reliability** in vehicles, not at demo reliability in labs.

**Deep dive — is it the true problem?**
- **Real part:** This is the strongest team-to-problem fit in the entire edition,
  and for a specific reason. The single hardest thing in embodied AI is not the
  model — it's **making a perception-and-control stack survive contact with a
  million real units in uncontrolled environments.** Almost nobody in robotics has
  ever done that. The Huawei ADS team has. Alibaba and Tencent co-investing at
  angel stage is them paying for exactly that scar tissue.
- **The catch — and China's regulator said it out loud:** H1 2026 embodied-AI
  funding in China hit **~¥93.5 billion, ~5× year-on-year, across 322 deals (+137%)**.
  Domestic analysis is blunt that business models are **severely homogeneous** —
  most players run the same "open-source foundation model + motion control" recipe
  tuned for one scenario. The **NDRC has publicly warned** about highly duplicative
  embodied-AI products "piling into" the market. When the state planner is warning
  about your sector's overcrowding, the sector-level thesis is already stressed.
- **Verdict:** ✅ True problem (reliability-at-scale is the real robotics wall, and
  almost no one is attacking it from that angle), ⚠️ inside a **visibly overheating
  sector**. The differentiation here is credible and specific — but a ¥7B valuation
  before a product means the team is being priced, not the traction.

### 2. Moonshot AI (Kimi K3) — demand exceeded the compute

**What's new:** Moonshot shipped **Kimi K3**, a **2.8-trillion-parameter open-weight
model**, ranking ~9th globally on Arena text and topping its coding leaderboard.
Revenue reportedly reached **~$300M ARR** (up from ~$200M in April). It is preparing
a **Hong Kong listing within ~6 months at up to $50B**.

**The most informative detail:** Moonshot **paused new sign-ups two days after
launch because demand exceeded its compute capacity.**

**Deep dive:** That pause is the single most honest data point in this edition. It
says the product demand is real (you don't cap signups on a product nobody wants),
*and* that the binding constraint on Chinese frontier AI is **compute, not talent or
model quality** — exactly what export controls were designed to produce. Meanwhile,
$300M ARR against a $50B target is a **~167× price-to-ARR multiple**. The problem
Moonshot solves is real and now revenue-validated; the **valuation** is the
speculative part, and it is speculating on compute access it does not currently have.

### 3. DeepSeek V4 — the price war is the product

**What's new:** **V4 became the stable version on July 24, 2026** as legacy endpoints
retired. **V4-Flash is priced at $0.14 input / $0.28 output per million** —
reported as roughly **100× cheaper than top US models** — while the strongest
variant scores **80.6%** on a leading software-engineering benchmark. DeepSeek is
pursuing a **Shanghai listing at up to $71B**.

**Deep dive:** Unchanged from last edition and still the most defensible thesis on
the board — **brute-force scaling is economically unsustainable, and efficiency is
the durable problem.** What's new is the intensity: at mid-July, **six of the top
ten models globally — and all of the top five — came from Chinese companies**
(Tencent, Xiaomi, DeepSeek, MiniMax, Moonshot, Z.ai). Frontier capability is
commoditizing faster than anyone priced in. The strategic question has flipped from
*"can China match frontier quality?"* to *"can anyone charge US-level prices once
80%-SWE-bench costs $0.28 per million tokens?"* Note that unlike Moonshot, **DeepSeek
has disclosed no comparable revenue figure** to anchor a $71B listing.

---

## Bottom line: which problems are the true ones?

| Startup | Country | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **Oak** | US/IL | AI agents broke identity governance | ✅ Strongest — real, compounding, **already GA with paying customers** |
| **墨奇智能** | 🇨🇳 | Embodied AI that survives mass production | ✅ Best team-to-problem fit; ⚠️ overheating sector, NDRC warning |
| **DeepSeek** | 🇨🇳 | Scaling is economically unsustainable | ✅ Most durable thesis; ❓ $71B with no disclosed revenue |
| **Moonshot** | 🇨🇳 | Frontier + monetizable LLM | ✅ Revenue-validated; ⚠️ ~167× P/ARR, compute-capped |
| **Glow** | 🇺🇸 | Shadow AI on employee endpoints | ✅ Real problem; ⚠️ product-or-feature risk vs. CrowdStrike/Defender |
| **Arrakis** | 🇬🇧🇫🇷 | AI ignores the 70% doing physical work | ✅ Real gap; ⚠️ same thesis that sank the 2015–20 industrial-AI wave |
| **Enigma** | 🇮🇱🇺🇸 | Robot *interfaces* block adoption | ⚠️ Right insight, likely wrong order — reliability binds before UX |
| **Pilot Protocol** | 🇺🇸 | Agents can't find/trust/pay each other | ❓ Premature; metrics don't survive arithmetic |

### Three patterns worth keeping

**1. The agent-governance cluster is the story of this cycle.** Glow ($180M), Oak
($60M) and Pilot Protocol ($4.5M) all launched within twelve days and all exist
*because agents are now running unsupervised inside companies.* Two are selling the
cure; one is arguably selling the disease. That is what a genuinely new problem
category looks like in its first weeks — nobody has agreed yet which side of it
they're on.

**2. Apply the 88% test to every entry above.** Forrester/Anaconda 2026 data show
**88% of enterprise agent pilots never reach production**, blocked by evaluation
gaps (64%), governance friction (57%) and model reliability (51%). Gartner puts it
near 89%; the survivors return ~171%. Notice that **none of those three blockers is
model intelligence.** Every startup here that attacks evaluation, governance, or
reliability (Oak, Glow, 墨奇) is aimed at a measured bottleneck. Every one that
attacks capability or experience (Enigma, Pilot) is aimed at something the data
does not yet say is binding.

**3. The tell is unchanged — and it worked again.** Last edition's rule: *when a
launch leads with its valuation instead of its problem, that's the tell.* This
edition adds a second: **when a launch leads with a traffic number, divide it by the
user count.** The most convincing companies here led with neither. Oak led with
"it's shipping." Moonshot led, involuntarily, with "we ran out of compute." Those
are the two hardest claims to fake.

---

### Sources
- [TechCrunch — Glow emerges from stealth at $1.2B valuation](https://techcrunch.com/2026/07/22/glow-emerges-from-stealth-at-1-2b-valuation-to-challenge-endpoint-security-in-the-ai-era/)
- [SecurityWeek — Endpoint security firm Glow launches with $180M](https://www.securityweek.com/endpoint-security-firm-glow-launches-with-180m-in-funding-at-1-2b-valuation/)
- [TechCrunch — Oak steps out of stealth with $60M](https://techcrunch.com/2026/07/15/backed-by-60m-in-funding-oak-steps-out-of-stealth-to-fix-the-identity-mess-that-ai-agents-are-making-worse/)
- [PR Newswire — Oak raises $60M for an AI-native Identity Operating System](https://www.prnewswire.com/news-releases/oak-raises-60m-in-seed-funding-to-build-the-ai-native-identity-operating-system-302826349.html)
- [Fortune — Arrakis emerges from stealth with $38M to bring AI to industry](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [The Next Web — Arrakis raises $38M for factories and supply chains](https://thenextweb.com/news/arrakis-ai-startup-38-million-stealth-industrial)
- [TechCrunch — Enigma raises $71M to make controlling a robot easy](https://techcrunch.com/2026/07/27/enigma-raises-70m-to-make-controlling-a-robot-as-easy-as-adjusting-the-volume/)
- [Unite.AI — Enigma emerges from stealth with $71M for robot interfaces](https://www.unite.ai/enigma-emerges-from-stealth-with-71m-for-robot-interfaces/)
- [Tech Startups — Pilot Protocol emerges from stealth with $4.5M](https://techstartups.com/2026/07/27/pilot-protocol-emerges-from-stealth-with-4-5m-to-build-the-internet-for-ai-agents/)
- [Version One Ventures — Announcing our investment in Pilot](https://versionone.vc/announcing-our-investment-in-pilot-the-internet-for-agents/)
- [The CODEW — Startup Funding Watch, July 31 2026](https://www.thecodew.com/2026/07/startup-funding-watch-ai-infrastructure-energy-mega-rounds-july-2026.html)
- [Crunchbase News — The week's 10 biggest funding rounds](https://news.crunchbase.com/venture/biggest-funding-rounds-ai-defense-fintech-robotics/)
- [虎嗅 — 阿里腾讯联手领投墨奇智能超10亿元](https://www.huxiu.com/article/4879350.html)
- [腾讯新闻 — 墨奇智能完成超10亿元天使轮融资](https://news.qq.com/rain/a/20260707A0408I00)
- [36氪 — 2026最受投资人关注人工智能/具身智能企业50](https://36kr.com/p/3899597215745664)
- [Fortune — China's Moonshot, Z.AI and DeepSeek are beating US labs on cost](https://fortune.com/2026/07/26/china-moonshot-deepseek-zai-kimi-challenging-us-ai-cost/)
- [TechXplore — Moonshot AI chases its "DeepSeek moment"](https://techxplore.com/news/2026-07-china-moonshot-ai-deepseek-moment.html)
- [unrot.co — Top 10 AI news, July 24 2026: China's IPO rush](https://unrot.co/blogs/today-top-10-ai-news-july-24-2026)
- [Crunchbase News — China and AI lead Asia's startup funding to a multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
- [Creole Studios — Why most AI agent pilots never scale](https://creolestudios.wordpress.com/2026/07/14/why-most-ai-agent-pilots-never-scale-and-what-the-11-are-doing-differently/)
- [beri.net — Gartner 2026 data: 89% of agent pilots never scale](https://www.beri.net/article/ai-agent-adoption-enterprise-2026-gartner-idc)
