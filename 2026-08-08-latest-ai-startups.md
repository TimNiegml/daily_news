# Daily News — Latest AI Startups (World, incl. US & China)

*Compiled: 2026-08-08*

The freshest AI startups of the past month, what problem each claims to solve,
and the harder question: **is that the *true* problem — the durable one — or a
narrative shaped to fit the funding cycle?**

> **What changed since the [2026-07-10 edition](./2026-07-10-latest-ai-startups.md):**
> That edition was about *model economics* — inference cost (Etched) and training
> efficiency (DeepSeek). This month the center of gravity moved twice: outward to
> **physical AI / world models** (Enigma, PsiBot, GigaAI), and downward to the
> unglamorous **last mile of enterprise deployment** (June AI, Arrakis). The
> frontier-model race has quietly stopped being where the *new* companies form.

---

## 🇺🇸 / 🌍 United States & rest of world

### 1. June AI — "the implementation model" (NYC, $20M pre-seed, Aug 3)

**What's new:** Out of stealth with **$20M pre-seed** led by Marc Benioff's TIME
Ventures, plus Michael Dell, Diane Greene, Aaron Levie, George Kurtz. Founders
are the Bonobo AI team (acquired by Salesforce, 2019) — Efrat Rapoport (CEO),
Idan Tsitiat (CTO), Barak Goldstein (President), Ohad Hen (Chief Architect).

**Stated problem:** Enterprise AI initiatives don't fail at the model — they
stall at **implementation**. Rolling a change across Salesforce, SAP, ServiceNow
and a decade of accumulated customization is slow, consultant-priced work. June
uses agents to analyze processes, migrate systems, deploy changes and support
adoption.

**Deep dive — is it the true problem?**
- **Real part:** Yes, and it's the most under-priced problem on this list. Five
  years inside Salesforce is exactly the vantage point from which you'd see that
  the bottleneck is not intelligence but **integration into messy, stateful,
  permission-bound systems of record**. The pain is measurable in SI billable
  hours — the customer already has a budget line for it.
- **The catch:** The moat is thin at the top and thick at the bottom. Anyone can
  claim "agents for implementation"; what's hard is the boring part — connectors,
  environment parity, rollback, audit, and the liability of an agent that
  mis-migrates production data. Also, the incumbents whose seat at the table this
  attacks (Accenture, Deloitte, the SI channel) are the same channel enterprise
  software sells *through*. Being Benioff-backed cuts both ways.
- **Verdict:** ✅ **True problem, correctly identified.** Execution risk is
  distribution and trust, not thesis. Pre-seed at $20M is the market pricing the
  founders' pattern-recognition, not traction — judge it on named logos in 12
  months.

### 2. Enigma — foundation models *and* interfaces for robots (Israel, $71M seed, Jul 27)

**What's new:** Out of stealth with a **$71M seed** led by Index Ventures and
Ribbit Capital, with Conviction and angels from OpenAI, Anthropic, DeepMind, xAI,
Cognition and Wiz. Founded under a year ago by Jonathan Jacobi and Gal Niv. They
shipped a live public demo (robots.online) letting anyone drive real robots.

**Stated problem:** Physical-world reliability is AI's biggest unsolved problem —
but Enigma's actual contrarian claim is narrower and more interesting: **robots
are held back as much by how humans communicate with them as by hardware or
model quality.** Goal: make operating a robot feel like adjusting phone volume,
across heterogeneous hardware, instead of bespoke robotics engineering per
platform.

**Deep dive — is it the true problem?**
- **Real part:** The hardware-agnostic control layer is a genuine gap. Every
  robot vendor rebuilds its own stack; nobody owns the abstraction. And the
  interface framing is a legitimately non-consensus insight — the field is
  saturated with VLA-model teams and starved of anyone thinking about the human
  side.
- **The catch:** Two hard problems bolted together. A foundation model *and* a
  novel UI paradigm is a lot for a seed-stage company, and the demo — impressive
  as public proof-of-life — is also the classic teleoperation-adjacent trap:
  interactive control demos look like autonomy and aren't. The unanswered
  question is who pays. "Easy to control" is a feature of a robot product; it is
  not obviously a product.
- **Verdict:** ⚠️ **Real gap, unproven that it's a business.** Best non-consensus
  idea in this edition; weakest evidence of a buyer. Watch for a hardware partner
  who ships Enigma as their default stack — that's the signal.

### 3. Also launched
- **Glow** (Jul 22): out of stealth with **$180M at a $1.2B valuation** —
  endpoint security rebuilt for the AI era. The true problem underneath: agents
  now execute code on endpoints, and EDR was designed for human-initiated
  behavior. A real category shift, priced very early.
- **Arrakis** (Jul 22, **$38M**): explicit bet that AI's biggest payoff is in
  **industrial sectors, not office work**. Contrarian and probably correct
  directionally; industrial sales cycles are the tax.
- **Ellis AI** (Jul 31, **$10M seed**, First Round / Khosla / Thrive): agents for
  **private-credit managers'** document-and-spreadsheet sprawl. Narrow, boring,
  high-margin — the healthiest shape of AI startup right now.

---

## 🇨🇳 China

### 1. PsiBot / 千寻智能 — the software brain, not the body (~$100M at $1.48B, Jul 23)

**What's new:** Closing ~**$100M at a $1.48B valuation**, led by **Chery
Automobile** with Lens Technology participating. ~$300M raised since founding in
2024. Building **world models** and a VLA (vision-language-action) platform.

**Stated problem:** Robots lack a usable model of physical reality. PsiBot's bet
is that **the defensible layer in embodied AI is the brain, not the body** —
hardware commoditizes, the policy model doesn't.

**Deep dive — is it the true problem?**
- **Real part:** The thesis is right in the abstract, and it's the same one
  Physical Intelligence is being priced on in the US. Chery as lead is the strong
  signal here: a strategic buyer with factories, not a financial investor — that's
  a deployment surface and a data flywheel, not just a check.
- **The catch:** **PsiBot is at least the 22nd Chinese embodied-AI unicorn in
  2026 alone** — up from three at the start of the year. The sector took ~$15.5B
  in H1 2026, roughly 5× year-on-year. When 22 companies share one thesis, the
  thesis is not the differentiator; distribution and real deployment data are.
  There is no plausible world in which 22 brain-layer winners exist.
- **Verdict:** ✅ Problem true / ⚠️ **field catastrophically overcrowded.** The
  automaker-led round is what separates this from the other 21.

### 2. GigaAI (极佳视界) — world models heading for the public market (~$3B, Jul 21)

**What's new:** Beijing-based, founded 2023, closing a round at ~**$3B** and in
talks for a **Hong Kong IPO this year — the first world-model company anywhere to
attempt it.** Integrates generative and action models so machines can interpret,
predict and act in real-world scenes (robotics, autonomous driving, games).

**Deep dive:** The technical problem — prediction of physical dynamics — is real
and arguably the most important open problem in AI right now. But the *newsworthy*
fact is the IPO, not the model, and that's the tell. Going public before world
models have a proven commercial application means **the public market is being
asked to underwrite research risk.** Compare to the July edition's Zhipu
observation: when the headline is the listing rather than the customer, discount
accordingly. ⚠️ **Real problem, premature liquidity event.**

### 3. The backdrop
- **DeepSeek:** raising at ~**$74B** (≈¥500B) ahead of a mainland IPO — weeks
  after a ~$7.4B June round at ~¥450B. Revenue reportedly nearing **$500M**.
  Against the July edition's $50B figure, that's a ~50% markup in under a month.
  The **efficiency thesis remains the most defensible in either country**, and now
  it has revenue attached — but the valuation is compounding faster than the ARR.
- **Kling AI:** ~**$2.8B raised at $18B** (Jul 2) — video generation.
- **AgiBot:** eyeing a HK listing at a reported **HK$156B** valuation.
- **Sector:** China has taken **$31.6B across 486 rounds** in 2026 to date, with
  at least six AI-model startups exploring IPOs. The exit window opening is the
  real story — it's how this cycle finds out what things are actually worth.

---

## Bottom line: which "problems" are the true ones?

| Startup | Country | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **June AI** | 🇺🇸 | Enterprise AI stalls at implementation, not intelligence | ✅ Most under-priced real problem here |
| **Ellis AI** | 🇺🇸 | Private-credit workflow sprawl | ✅ Narrow, boring, buyer already exists |
| **Glow** | 🇮🇱/🇺🇸 | EDR assumes humans, not agents, run code | ✅ Real shift, ⚠️ priced very early |
| **Arrakis** | 🇺🇸 | AI's payoff is industrial, not office | ✅ Likely right, slow sales cycles |
| **Enigma** | 🇮🇱 | Robots are limited by the human interface | ⚠️ Best non-consensus idea, no proven buyer |
| **PsiBot** | 🇨🇳 | The brain is defensible, the body isn't | ✅ True, ⚠️ 22 unicorns share this thesis |
| **GigaAI** | 🇨🇳 | Machines can't predict physical dynamics | ⚠️ Real problem, premature IPO |
| **DeepSeek** | 🇨🇳 | Brute-force scaling is unsustainable | ✅ Still the strongest thesis in either country |

### Three patterns worth holding onto

1. **The durable problems got smaller and more specific.** June AI (deployment),
   Ellis (private credit), Arrakis (industrial) all name a buyer with an existing
   budget line. The shakiest entries — GigaAI, and the embodied-AI unicorn class
   generally — name a *capability*. A capability is not a problem; someone paying
   to have it is.

2. **Physical AI is where the crowd went, in both countries simultaneously.**
   That symmetry is itself informative: US and Chinese capital independently
   concluded that text is done and atoms are next. They may both be right about
   the direction and both wrong about the timing — 22 Chinese unicorns and a 5×
   funding jump in six months is not what a rationally-priced frontier looks like.

3. **The tell held.** Last month's heuristic — *when a launch leads with its
   valuation instead of its problem, that's the tell* — sorted this month's list
   correctly without modification. June AI ($20M) and Ellis ($10M) led with the
   problem. GigaAI led with the IPO. Note which ones you could describe to a
   customer in one sentence.

---

### Sources
- [FinSMEs — June AI raises $20M pre-seed](https://www.finsmes.com/2026/08/june-ai-raises-20m-in-pre-seed-funding.html)
- [GlobeNewswire — June AI emerges from stealth](https://www.globenewswire.com/news-release/2026/08/03/3337641/0/en/june-ai-emerges-from-stealth-to-reinvent-enterprise-software-implementation-for-the-ai-era.html)
- [citybiz — June AI launches with $20M to automate enterprise software implementation](https://www.citybiz.co/article/882895/june-ai-launches-with-20-million-to-automate-enterprise-software-implementation/)
- [Calcalist/Ctech — Enigma emerges from stealth with $71M seed](https://www.calcalistech.com/ctechnews/article/h1tdxjhrgx)
- [Unite.AI — Enigma emerges from stealth to rethink how humans control robots](https://www.unite.ai/enigma-emerges-from-stealth-with-71m-for-robot-interfaces/)
- [citybiz — Enigma: AI foundation models for robotics](https://www.citybiz.co/article/879604/enigma-emerges-from-stealth-with-71-million-seed-round-to-build-ai-foundation-models-for-robotics/)
- [Calcalist/Ctech — Glow emerges from stealth with $180M at $1.2B](https://www.calcalistech.com/ctechnews/article/hky511mc4gx)
- [Fortune — Arrakis exits stealth with $38M to bring AI to industry](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [Bloomberg — China's PsiBot hits $1.48B valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [TNW — PsiBot hits $1.48bn betting on world models](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [TechTimes — Chery bets on PsiBot's VLA platform](https://www.techtimes.com/articles/321342/20260723/chery-bets-psibots-vla-platform-china-births-another-embodied-ai-unicorn.htm)
- [Bloomberg — GigaAI seeks 2026 Hong Kong IPO, a first for world models](https://www.bloomberg.com/news/articles/2026-07-21/china-s-gigaai-seeks-2026-hong-kong-ipo-in-first-for-world-model)
- [China Money Network — GigaAI leads world model startups in race to IPO](https://www.chinamoneynetwork.com/2026/07/21/chinas-gigaai-leads-world-model-ai-startups-in-race-to-ipo)
- [Outlook Business — DeepSeek, Moonshot, GigaAI: why China's AI startups are rushing for IPO](https://www.outlookbusiness.com/deeptech/deepseek-moonshot-gigaai-why-chinas-ai-startups-are-rushing-for-ipo)
- [Manila Times / Reuters — DeepSeek to raise at $74B ahead of onshore IPO](https://www.manilatimes.net/2026/07/20/business/foreign-business/chinas-deepseek-to-raise-fresh-capital-at-74-billion-valuation-ahead-of-onshore-ipo-sources-say/2387159)
- [PYMNTS — DeepSeek revenue nears $500M](https://www.pymnts.com/news/artificial-intelligence/2026/deepseek-revenue-nears-500-million-as-chinese-ai-startup-eyes-ipo/)
- [Crunchbase News — China and AI lead Asia's startup funding to multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
- [Tracxn — China startup funding 2026](https://tracxn.com/d/geographies/china/__cTiwqvVW-5evwYDd8W4-cCm8bFy5C0-C2tbSOTsJhJI)

*Figures are as reported by the sources above; several rounds are described as
"in talks" or "closing" and are not yet confirmed closings.*
