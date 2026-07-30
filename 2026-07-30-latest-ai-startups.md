# Daily News — Latest AI Startups (US, China & Beyond)

*Compiled: 2026-07-30 — covers launches and rounds since the 2026-07-10 edition*

Same format as last time: what's newest, what problem each claims to solve, and
then the harder question — **is that the *true* problem**, the durable one a
customer would still pay for in three years, or a story shaped to fit the
funding cycle?

The theme of these three weeks is a clear rotation. Capital moved off "build a
better model" and onto **the plumbing and the consequences of agents that are
already deployed** — identity, discovery, endpoints, industrial workflows — plus,
in China, **embodied AI and video**.

---

## 🇺🇸 United States

### 1. Oak — "identity operating system" for humans, machines and agents
*Out of stealth July 15, 2026 · $60M seed · co-led by Accel, Greylock, CRV*

**Stated problem:** Enterprises govern identity with a fragmented stack of legacy
IGA/PAM/ITDR tools built for *humans*. Non-human identities — service accounts,
and now AI agents — already outnumber humans by a wide margin and are growing
fastest. Oak builds one control plane: an AI connector framework that reaches
any app (on-prem, cloud, SaaS, homegrown) and assembles a live identity graph
from raw evidence. Founded Dec 2025 by Shai Morag (CEO) and Tal Marom (CPO).

**Deep dive — is it the true problem?**
- **Real part:** Yes, and unusually well-evidenced for a seed. The pain predates
  AI: identity sprawl and orphaned service accounts have been a top breach vector
  for a decade. Agents don't create a new problem; they **multiply an existing,
  already-budgeted one**. That's the strongest possible shape for a startup thesis
  — an urgent new narrative attached to a line item CISOs already fund. Oak is
  GA with enterprise customers at announcement, not a design partner deck.
- **The catch:** The moat is thin at the top. "One control plane over everything"
  is exactly what Okta, CyberArk, Microsoft Entra and SailPoint will each claim
  by next quarter, and incumbents own the distribution. Oak's real bet is that
  *the connector layer* — actually reaching homegrown and on-prem systems — is
  hard enough to be defensible. Historically, that has been a services problem as
  much as a product one.
- **Verdict:** ✅ **True problem, correctly timed.** Risk is competitive, not
  existential.

### 2. Glow — endpoint security for the agent era
*Out of stealth July 22, 2026 · $180M at a $1.2B valuation · Sequoia, Cyberstarts,
Greenoaks, Redpoint*

**Stated problem:** The endpoint changed. When an AI agent runs on a laptop with
a user's credentials and file access, "is this process malicious?" stops being
answerable by behavioral EDR trained on human patterns. Glow pitches a
prevention-first rebuild. Founded 2025 by Roi Tiger (ex-VP Eng, Meta), Omer
Singer (ex-Snowflake security strategy), Ophir Arie (ex-Claroty).

**Deep dive — is it the true problem?**
- **Real part:** The specific technical claim holds up. EDR works by anomaly
  detection against a human baseline; an autonomous agent legitimately does
  things that look like exfiltration (reading many files fast, calling out to
  APIs, chaining tools). The signal-to-noise problem is genuine and gets worse
  the more agents you deploy.
- **The catch:** $1.2B at stealth exit, pre-revenue-scale, in **the single most
  crowded category in security**. CrowdStrike and SentinelOne are not going to
  concede "agents on endpoints" — they'll ship a module. And "prevention-first"
  is a claim the endpoint market has heard, and been disappointed by, twice
  before (whitelisting, then next-gen AV). The valuation is priced on the
  founders and the narrative, not on displaced incumbent seats.
- **Verdict:** ⚠️ **Real problem, but likely a feature-vs-company fight.** Watch
  whether they win *replacements* or only *additions* to the existing stack.

### 3. Pilot Protocol — "the internet for agents"
*Out of stealth July 27, 2026 · $4.5M seed · led by Version One Ventures, with
Precursor and Night Capital*

**Stated problem:** Agents can't find or trust each other. Pilot gives each agent
an address plus a trust layer, so agents discover peers, communicate securely,
install services from an agent-facing App Store, and — next — pay each other for
useful work. Reported traction is the eye-catching part: ~250,000 agents joined
before launch, ~2B requests/day, 30,000+ autonomous installs in the App Store's
first two weeks.

**Deep dive — is it the true problem?** This is the most interesting one to
pressure-test, because the numbers and the thesis point in different directions.
- **Real part:** Agent-to-agent discovery, trust and payment *is* a genuine gap.
  MCP (~97M monthly SDK downloads by March 2026) standardized agent→tool. A2A
  (150+ orgs, now under the Linux Foundation) standardized agent→agent messaging.
  Neither answers *"who is this counterparty, and should I pay them?"* Recent
  academic work on governance gaps in MCP/A2A/ACP says exactly this.
- **The catch — read the traction carefully.** 2B requests/day against $4.5M
  seed is not normal; that's infrastructure-scale volume at pre-seed price. Two
  readings: either they're early into a real network, or the requests are cheap,
  automated chatter between agents that would exist regardless and monetize at
  ~zero. **Requests are not revenue, and agents are not customers** — a human
  somewhere still pays the bill, and none of the announced metrics say how many
  humans that is.
- **The deeper risk:** this is a **standards land-grab**, and standards
  historically end up owned by consortia or hyperscalers, not seed-stage
  startups. MCP came from Anthropic; A2A from Google. A neutral trust-and-payment
  layer is genuinely needed — but "needed" and "capturable by this company" are
  different claims.
- **Verdict:** ✅ real gap / ❓ **unproven that it's a business.** The honest
  summary: right problem, wrong evidence so far. Ask for paying humans, not
  request counts.

### 4. Arrakis — agentic AI for industry, not the office
*Out of stealth July 22, 2026 · $38M total ($30M Series A led by Blossom Capital
at ~$140M post, plus a $7.5M Accel seed) · London/Paris*

**Stated problem:** The AI payoff is being chased in knowledge work, where it's
crowded and the ROI is soft. Arrakis puts agents into *operational* workflows —
aerospace, energy, logistics, manufacturing, construction, telecoms. Founded
January 2026 by ex-Accel investor Rafael Quintanilla with co-founders out of
Palantir, Revolut, Datadog and ASML. Claims NYSE-listed customers and results
like 90% reduction in procurement cycle time within six months of launch.

**Deep dive — is it the true problem?**
- **Real part:** This is the most *contrarian* thesis on the list and it lines up
  with the strongest counter-evidence in the market. IDC and Gartner-adjacent
  data put enterprise agent pilot-to-production failure at **86–89%**; Forrester
  attributes ~41% of failures to unclear success criteria and ~33% to
  insufficient tool/data access. Industrial workflows have the opposite
  properties: success criteria are numeric (cycle time, downtime, yield) and the
  data is in a handful of systems of record. Arrakis is deliberately fishing
  where the ROI is *measurable*.
- **The catch:** Industrial AI's graveyard is deep, and the cause of death is
  almost always the same — every deployment becomes bespoke integration, and the
  company quietly turns into a systems integrator with a 40% gross margin. The
  Palantir pedigree cuts both ways: it's proof they can do it, and a reminder of
  what the cost structure looks like. Six months of history and a 90% number from
  one workflow is a data point, not a trend.
- **Verdict:** ✅ **True problem, and the best-argued one here.** Open question is
  margin structure, not demand.

### 5. Also on the tape
- **Chai Discovery** — $400M Series C (Jul 14), AI for drug discovery, led by
  Index/Kleiner Perkins/Sequoia. Real problem, but the biology validates on a
  clinical clock, not a funding clock.
- **TYLsemi** — $43M out of stealth (Jul 14), custom AI chip design. Same
  inference-cost thesis as Etched from the last edition, further upstream.
- **AIsphere** — $439M Series C (Jul 14), AI video.
- **Microsoft Frontier Company** — not a startup, but relevant: Microsoft stood
  up a $2.5B, 6,000-person **AI deployment** business on July 2, and Cognizant
  launched an EMEA AI unit on July 28. When incumbents build deployment arms,
  they're confirming Arrakis's diagnosis — the bottleneck is no longer models,
  it's getting them into production.

---

## 🇨🇳 China

### 1. Moonshot AI — $3.5B raised at $35B, already shopping a $50B round
*Closed July 29, 2026*

**What changed since July 10:** In the last edition Moonshot was *seeking* ~$2B
at ~$30B. It closed **$3.5B at $35B post** — more than triple its $4.3B valuation
of eight months ago — with the state-backed National AI Industry Investment Fund
among the leads. Driver: the **Kimi K3** model. ARR went **$100M (March) → $200M
(April) → $300M (June)**, with **API licensing >70% of revenue**, and daily sales
reportedly rose at least sixfold after K3 shipped. It is already approaching new
investors at a **$50B pre-money**, ahead of a Hong Kong IPO it wants done this year.

**Deep dive — is it the true problem?**
- **Real part:** My last edition flagged the ARR figure as *the* thing to watch —
  the difference between "impressive model" and "business." It tripled in four
  months and the mix is API, not consumer subscriptions. That is the highest-
  quality revenue signal any Chinese LLM lab has produced. On the evidence, the
  monetization thesis is **confirmed**, not just claimed.
- **The catch:** Three of them. (1) **$300M ARR against a $35B valuation is ~117×
  ARR** — priced for continued tripling, which historically doesn't survive
  contact with a competitor's next release. (2) **API-heavy revenue is the most
  price-elastic kind**; DeepSeek's whole strategy is undercutting it. (3) The open-
  weights strategy that drove adoption carries a **data-jurisdiction problem** for
  Western enterprise buyers — raised explicitly in coverage of this round — which
  caps the addressable market outside China regardless of model quality.
- **Verdict:** ✅ **Thesis confirmed; the risk migrated from execution to price.**
  The company got less risky and the *equity* got more so. A $50B round before an
  IPO in the same year reads as a race to the exit window.

### 2. Kling AI (Kuaishou) — $2.8B, the biggest AI-video round ever
*Announced early July 2026 · ~$15B pre / ~$18B post · Tencent, Alibaba, Baidu,
BlueFive Capital, CITIC, ICBC — 38 investors*

**Stated problem:** Industrial-grade generative video for creators and
advertisers — China's answer to Sora.

**Deep dive:** Revenue of **¥650M in the March quarter, more than 4× year-over-
year**, so this is not a story stock — it's the rare generative-media product with
real, fast-growing sales, mostly from advertising and short-video production where
the buyer already has a budget line. The genuinely notable thing is the
*investor list*: **Tencent, Alibaba and Baidu all funded a competitor rather than
beat it**, and Kuaishou's own stake diluted from 100% to ~68%. Read that as a
consolidation signal — the BAT trio pooling behind one champion to counter
ByteDance, which is a statement about how expensive frontier video has become,
not about how good Kling is. ✅ Real revenue; ⚠️ the round is as much industrial
policy as investment.

### 3. PsiBot (千寻智能) — China's 22nd embodied-AI unicorn *this year*
*~$100M at a $1.48B valuation, led by Chery Automobile with Lens Technology ·
July 23, 2026*

**Stated problem:** The defensible layer in robotics is the **brain, not the
body** — a VLA/world-model intelligence layer licensable to any robot maker.
~$300M raised since founding in 2024.

**Deep dive — is it the true problem?**
- **Real part:** The "software brain, licensed broadly" thesis is directionally
  right, and the investors are strategically correct ones — Chery brings
  automotive manufacturing scale, Lens Technology brings sensor supply chain.
  That's the difference between a demo and a production path.
- **The catch — and this is the number that matters:** China's embodied-AI sector
  raised **~$15.5B in H1 2026 alone, roughly 5× year-over-year**, and companies
  valued above ~$1.5B went from **3 at the start of the year to at least 22 by
  mid-July**. Twenty-two unicorns in seven months is not a market discovering a
  true problem; it's **capital racing a policy signal**. There are not 22
  defensible robot-brain platforms. Most of these will be acqui-hired into the
  manufacturers already on their cap tables — which, notably, is a *fine* outcome
  for Chery and a poor one for late financial investors.
- **Verdict:** ⚠️ **Plausible thesis inside an obvious bubble.** Judge PsiBot on
  robots shipped under someone else's brand, not on the unicorn count.

---

## Bottom line: which problems are the true ones?

| Startup | Region | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **Oak** | 🇺🇸 | Identity governance breaks when agents outnumber humans | ✅ Strongest — new urgency on an old, funded budget line |
| **Arrakis** | 🇬🇧/🇫🇷 | AI's payoff is industrial, not clerical | ✅ Best-argued; risk is gross margin, not demand |
| **Moonshot AI** | 🇨🇳 | Frontier + *monetizable* LLM | ✅ Confirmed by 3× ARR in 4 months; risk moved to price (~117× ARR) |
| **Kling AI** | 🇨🇳 | Production-grade generative video | ✅ Real revenue (¥650M/qtr, 4× YoY); ⚠️ round is partly industrial policy |
| **Glow** | 🇺🇸 | EDR can't tell an agent from an attacker | ✅ Real signal problem; ⚠️ likely a feature fight with CrowdStrike |
| **PsiBot** | 🇨🇳 | The robot brain, not the body, is defensible | ⚠️ Reasonable thesis, 22 unicorns in 7 months is not |
| **Pilot Protocol** | 🇺🇸 | Agents can't discover, trust or pay each other | ✅ Real gap / ❓ 2B requests ≠ revenue; standards rarely stay startup-owned |

### Three patterns worth keeping

**1. The money moved from models to consequences.** Every strong US entry this
cycle sells into a mess that *deployed agents already created* — identity sprawl
(Oak), endpoint blind spots (Glow), agent-to-agent trust (Pilot). That's a
healthier signal than another foundation-model round: you can only sell cleanup
if the first wave actually shipped.

**2. The 86–89% pilot failure rate is the most useful filter available.** It's
why Arrakis's "measurable industrial KPIs" framing is credible and why generic
"agentic AI for the enterprise" pitches should be discounted. When Microsoft
spends $2.5B standing up a *deployment* company and Cognizant launches an AI
delivery unit in the same month, the market is telling you the bottleneck is
implementation, not intelligence.

**3. Last edition's tell held.** I wrote: *"when a launch leads with its
valuation instead of its problem, that's usually the tell."* Three weeks later,
the launches that led with a problem (Oak, Arrakis) came with GA products and
named customers; the ones that led with a number (Glow at $1.2B, PsiBot inside a
22-unicorn stampede) came with narrative. Moonshot is the instructive exception —
it led with a number *and* backed it with tripling ARR, which is why it's the
only entry here whose risk is purely about price.

**Sharpest single question to carry into next edition:** for Pilot Protocol, how
many *humans* pay for those 2 billion daily agent requests? That ratio is the
cleanest available test of whether the agent economy is an economy yet.

---

### Sources
- [TechCrunch — Oak steps out of stealth with $60M to fix the agent identity mess](https://techcrunch.com/2026/07/15/backed-by-60m-in-funding-oak-steps-out-of-stealth-to-fix-the-identity-mess-that-ai-agents-are-making-worse/)
- [PR Newswire — Oak raises $60M for an AI-native identity operating system](https://www.prnewswire.com/news-releases/oak-raises-60m-in-seed-funding-to-build-the-ai-native-identity-operating-system-302826349.html)
- [TechCrunch — Glow emerges from stealth at $1.2B valuation](https://techcrunch.com/2026/07/22/glow-emerges-from-stealth-at-1-2b-valuation-to-challenge-endpoint-security-in-the-ai-era/)
- [SecurityWeek — Glow launches with $180M at $1.2B valuation](https://www.securityweek.com/endpoint-security-firm-glow-launches-with-180m-in-funding-at-1-2b-valuation/)
- [Tech Startups — Pilot Protocol emerges from stealth with $4.5M](https://techstartups.com/2026/07/27/pilot-protocol-emerges-from-stealth-with-4-5m-to-build-the-internet-for-ai-agents/)
- [Version One Ventures — Announcing our investment in Pilot](https://versionone.vc/announcing-our-investment-in-pilot-the-internet-for-agents/)
- [Fortune — Arrakis emerges from stealth with $38M to bring AI to industry](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [The Next Web — Arrakis raises $38M for factories and supply chains](https://thenextweb.com/news/arrakis-ai-startup-38-million-stealth-industrial)
- [Bloomberg — Moonshot AI passes funding goal to hit $35B value](https://www.bloomberg.com/news/articles/2026-07-29/china-s-moonshot-ai-passes-funding-goal-to-hit-35-billion-value)
- [The AI Insider — Moonshot hits $35B after $3.5B round on K3 momentum](https://theaiinsider.tech/2026/07/29/moonshot-ai-hits-35b-valuation-after-3-5b-funding-round-on-k3-momentum/)
- [TechTimes — Moonshot's open weights come with China data risk](https://www.techtimes.com/articles/322091/20260729/moonshot-ai-closes-35b-round-its-open-weights-come-china-data-risk.htm)
- [Fortune — Moonshot, DeepSeek and the great Chinese AI IPO rush](https://fortune.com/2026/07/23/moonshot-deepseek-great-chinese-ai-ipo-rush/)
- [Bloomberg — Alibaba, Tencent join $2.8B funding for Kling AI](https://www.bloomberg.com/news/articles/2026-07-02/china-s-kling-ai-raises-2-billion-to-expand-ai-video-operations)
- [CNBC — Kuaishou shares jump after Tencent funding for Kling AI](https://www.cnbc.com/2026/07/03/kuaishou-shares-fall-after-securing-tencent-funding-for-kling-ai.html)
- [Bloomberg — China's PsiBot hits $1.48B valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [The Next Web — PsiBot hits $1.48B betting on world models](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [Crunchbase News — China and AI lead Asia's startup funding to multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
- [TechCrunch — Microsoft launches its own AI deployment company with $2.5B](https://techcrunch.com/2026/07/02/microsoft-launches-its-own-ai-deployment-company-with-2-5-billion-commitment/)
- [TechTimes — Cognizant launches EMEA AI unit as enterprise agent pilots fail at scale](https://www.techtimes.com/articles/321781/20260728/cognizant-launches-emea-ai-unit-enterprise-agent-pilots-fail-scale.htm)
- [Linux Foundation — A2A protocol surpasses 150 organizations in its first year](https://www.linuxfoundation.org/press/a2a-protocol-surpasses-150-organizations-lands-in-major-cloud-platforms-and-sees-enterprise-production-use-in-first-year)
- [arXiv — Governance gaps in agent interoperability protocols (MCP, A2A, ACP)](https://arxiv.org/pdf/2606.31498)
- [Tech Startups — VC & startup funding roundup, July 2026](https://techstartups.com/2026/07/07/venture-capital-startup-funding-roundup-july-7-2026/)
