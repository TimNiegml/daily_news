# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-31 · Covers launches from ~July 15–29, 2026*

Previous edition: [2026-07-10](./2026-07-10-latest-ai-startups.md) (Etched, Prometheus,
Moonshot, DeepSeek, Zhipu).

This edition covers the startups that actually launched or priced a round in the
**second half of July 2026** — verified by announcement date, not by roundup-post
date. For each: the problem they *say* they solve, then the harder question —
**is that the true problem, or a fundable framing of it?**

Two themes dominate this window, and they are the two ends of the same story:
**robots that learn from the physical world**, and **software to keep the agents
we already deployed from doing damage**.

---

## 🇺🇸 / 🌍 United States & Europe

### 1. Walden Robotics — general-purpose robots, already on a Toyota line

**What's new (July 15, 2026):** Cambridge, MA. Out of stealth with a **$300M
seed at a $1.1B valuation**, co-led by **Toyota** and Deviation Capital, with
NVIDIA, Boeing, Samsung Ventures, Prologis Ventures and CoreWeave Ventures. Its
tech descends from **Toyota Research Institute's Large Behavior Models** (LBMs),
which map sensor input + natural-language instruction to robot behavior. Robots
are reportedly **already in production at a Toyota plant in North America**.

**Stated problem:** Industrial robots are brittle and task-specific. Every new
task is a re-engineering project, so automation stalls wherever variation is
high. Walden's claim: build robots that **keep learning while doing useful
work**, rather than being reprogrammed.

**Deep dive — is it the true problem?**
- **Real part:** Yes, and this is the most *evidenced* claim in this edition.
  The bottleneck in factory automation has never been raw robot capability — it's
  the **integration cost per task**. A general-purpose learner amortizes that cost.
  Crucially, Walden leads with a **deployment**, not a demo reel. In a field
  where "general-purpose humanoid" usually means a video, being in a live Toyota
  plant is the single strongest signal here.
- **The catch:** Toyota is simultaneously the **investor, the technology
  ancestor (TRI), and the customer**. That triangle makes the deployment much
  less independent than it reads. The honest test is not "does it work at
  Toyota" but "does a **non-investor** manufacturer, with different tooling and
  no strategic stake, deploy it and keep it." Until then, the proof point is
  partly a related-party transaction.
- **Second catch:** "Continuously learning in production" is a **safety and
  change-control** claim as much as an ML one. Regulated manufacturing lines
  require validated, frozen processes. A robot whose behavior drifts between
  Tuesday and Thursday is a QA problem, not just a feature. Nobody in the
  coverage explains how the learning loop is gated.
- **Verdict:** ✅ **True problem, unusually well-evidenced** — with the caveat
  that the evidence is captive. Watch for the first arms-length customer.

### 2. Neo — a control layer for the agents already inside the enterprise

**What's new (July 20, 2026):** Boston-based, American-Israeli. Launched with
**$100M** ($75M Series A co-led by **a16z** and **Bessemer**, plus a previously
undisclosed $25M seed). Founders are security operators, not researchers:
**Nick Warner (CEO), Shlomi Salem (CPO), Eran Shirazi (CTO)** — SentinelOne, Wiz,
Palo Alto Networks. The product inventories, attributes and governs AI agents,
agentic software, AI-enabled apps, browsers and identities in real time.

**Related:** **NewCore** raised **$66M** to give AI agents *corporate
identities* — the authentication half of the same problem. Neo's explicit bet is
that the bigger market is **not "who is this agent" but "what is it allowed to
do."**

**Stated problem:** Enterprises deployed agents faster than they built any way to
see or constrain them. Gartner expects agentic capability in enterprise apps to
go from **5% (2025) to 40% (end of 2026)**. Nobody has an inventory.

**Deep dive — is it the true problem?**
- **Real part:** This is the **most obviously true problem in this edition**, and
  it isn't a prediction — it's already-accrued debt. Agents authenticate with
  human credentials, inherit human permissions, act at machine speed, and leave
  audit trails that attribute their actions to a *person*. Every one of those is
  a live incident-response failure today. The shadow-IT analogy is exact, except
  shadow IT didn't have write access and a budget.
- **The catch — and it's the real one:** the problem is true; **the category may
  not survive as a company.** Control planes for identity and action are exactly
  what CrowdStrike, Palo Alto, Wiz/Google, Okta and Microsoft consider *their*
  surface. Historically this shape of security startup gets acquired rather than
  becoming the platform. Founders from SentinelOne/Wiz/PANW is a **feature for
  execution and distribution — and a tell about the likely exit**.
- **The subtler risk:** a control layer bolted *outside* the agent runtime sees
  agents through their network and identity exhaust. As agent frameworks ship
  native governance (and the model vendors ship permissioning), the external
  observer's view degrades to what the platforms choose to expose. The durable
  version of this business has to get **inside** the runtime.
- **Verdict:** ✅ **True problem, urgent and under-served.** ⚠️ Uncertain whether
  it's a *company-sized* problem or a **feature the incumbents absorb** in 24
  months. Two startups ($100M + $66M) splitting the same problem into "identity"
  and "authorization" in the same month is itself a sign the market is being
  defined faster than it's being validated.

### 3. Arrakis — an "AI operating system" for industrial companies

**What's new (July 22, 2026):** London/Paris, **seven months old** (founded
January 2026). **$38M total** — a $30M Series A led by Blossom Capital with
Accel, GFC, MainObject and Rerail, on top of Accel's $7.5M seed. **$140M
post-money.** Angels include Datadog CEO Olivier Pomel and OpenAI's head of
business products Olivier Godement. Founders: ex-Accel investor **Rafael
Quintanilla** with **Haroun Beltaifa, Romain Fouilland, Mikhail Galkov** —
Palantir, Datadog, ASML, Revolut, DeliveryHero.

**Stated problem:** AI's payoff is in **aerospace, energy, logistics and
manufacturing — not office work**, and the blocker is the **"last mile"**: most
industrial AI pilots never reach production.

**Deep dive — is it the true problem?**
- **Real part:** The last-mile framing is **correct and well-documented**. Pilot
  purgatory in industrials is not a model-quality problem — it's messy operational
  data, safety cases, union and process constraints, and 30-year-old systems of
  record. Picking the sectors everyone else skipped is a genuinely differentiated
  read on where the margin is.
- **The catch:** "last mile" is a **description of the difficulty, not a
  solution to it**. The reason industrial AI stalls is that the hard part is
  *irreducibly bespoke per site*. A horizontal "AI OS" is the framing that gets
  funded; the delivered thing is usually **forward-deployed engineers doing
  integration** — a services business wearing a platform's valuation. That is
  precisely the Palantir pattern, and a Palantir alum co-founded it. Palantir
  eventually made it work — over ~20 years, with famously heavy deployment cost.
- **Sharpest concern:** **$140M post-money at seven months old, pre-evidence.**
  Nothing in the coverage describes a production deployment. That's a bet on the
  founding team's networks and on the thesis, not on validated pull.
- **Verdict:** ✅ **True problem, correctly identified.** ❓ **Unproven that it's
  solvable as a product** rather than as consulting. The thesis is better than
  the evidence.

### 4. Enigma — a hardware-agnostic intelligence layer for any robot

**What's new (July 27, 2026 — the freshest item here):** Israeli, founded by
**Unit 8200 veterans Jonathan Jacobi and Gal Niv**. **$71M seed** led by **Index
Ventures** and **Ribbit Capital**. Building hardware-agnostic models so any robot
is "effortless to control," and launched what it calls the first **live public
robotics experience** — anyone online can interact with **100+ AI-powered
robots**.

**Deep dive — is it the true problem?**
- **Real part:** Robotics is fragmented in exactly the way that makes a portable
  intelligence layer valuable — every vendor's stack is its own island, so
  capability doesn't compound across the industry. "Model once, run on any
  embodiment" is a legitimately large prize.
- **The catch:** **hardware-agnostic control is the oldest unsolved promise in
  robotics.** Physical behavior does not abstract cleanly: latency, kinematics,
  actuator dynamics and sensor placement leak through every abstraction you build
  over them. ROS is the cautionary tale — it *did* become a common layer, and
  captured very little of the value.
- **The strategic bind:** the customers for a licensed intelligence layer are
  **robot makers, who consider that layer their differentiation**. Selling brains
  to companies whose valuations rest on having their own brains is structurally
  hard. Note that PsiBot below has *exactly* the same platform thesis — and has
  answered this bind by taking money from manufacturers instead of selling to
  them.
- **On the public robot demo:** genuinely clever distribution and a real data
  flywheel — teleoperated public interaction is training data. It is also a
  **demo, not a deployment**, and should be read as marketing until an industrial
  customer appears.
- **Verdict:** ⚠️ **Real problem, historically brutal.** $71M at seed is priced
  on team pedigree and thesis. The demo is impressive; it isn't evidence.

---

## 🇨🇳 China

### 1. PsiBot (Lingchu Intelligence) — world models, funded by the supply chain

**What's new (Bloomberg, July 23, 2026):** Beijing-based. Finalizing **~$100M at
a $1.48B valuation**, led by carmaker **Chery Automobile** with **Lens
Technology** (precision glass supplier to Apple and Tesla). Founded 2024;
**~$300M raised** to date. It builds **world models** — AI that lets robots and
autonomous vehicles perceive and act in the physical world — positioned not as a
robot company but as an **intelligence layer licensable to any robot maker**. It
is at least the **22nd Chinese embodied-AI unicorn of 2026**.

**Deep dive — is it the true problem?**
- **Real part:** World models are the correct technical bet. The binding
  constraint in embodied AI is that robots **cannot learn from the internet the
  way LLMs did** — physical interaction data is scarce and expensive. A model
  that predicts physical consequences is the most credible route around that.
  This is a genuine, foundational problem, not a wrapper.
- **The strategically smart part:** compare with Enigma. Both sell an
  intelligence layer to robot makers. PsiBot took investment from **a carmaker
  and a precision manufacturer**, converting the "why would OEMs buy your brain"
  objection into **strategic alignment plus supply-chain access**. In embodied
  AI, manufacturing depth is the scarce resource, and Chery/Lens supply it.
  This is the better answer to the same bind.
- **The catch — and it's structural, not company-specific:** **22 unicorns in one
  sector in seven months.** China's embodied-AI sector raised **>CNY 105B (~$15.5B)
  in H1 2026, roughly 5x year-on-year**; companies valued above CNY 10B went from
  **3 last year to at least 22**. Chinese coverage is already using the phrase
  **"elimination round."** Nothing about PsiBot's technology is disproven by
  that — but a $1.48B price set inside a five-fold, one-half-year capital surge
  is set by **competition among investors**, not by revenue.
- **Verdict:** ✅ **True problem** (physical-world data scarcity), ✅ **well-structured
  answer** (world models + OEM alignment), ⚠️ **priced inside a bubble**. Of the
  robotics names in this edition, PsiBot's *strategy* is the most coherent; its
  *valuation* is the least independent of sector froth.

### 2. The sector signal — a five-fold surge, and the word "elimination"

The individual deal matters less than the aggregate: **~$15.5B into Chinese
embodied AI in H1 2026, ~5x YoY, 22+ unicorns, IPO momentum building.** Two
readings, and both are partly right:

- **Bull:** China is doing to robotics what it did to EVs and batteries —
  flooding the sector, letting a dozen contenders fight, and letting the supply
  chain (Chery, Lens, BYD-class manufacturers) make hardware cheap. That process
  genuinely produced world-beating EV firms. It also produced a lot of corpses.
- **Bear:** 22 unicorns implies 22 companies each valued as if it will be one of
  the two or three that survive. Arithmetically, most of that value is already
  wrong. The "elimination round" language in domestic coverage suggests the
  market knows it.

**The honest read:** the sector-level bet (physical AI is the next platform) is
probably true; the company-level prices are probably not, and it will be hard to
tell winners from survivors until compute-cheap, capital-scarce conditions
return.

---

## Bottom line: which "problems" are the true ones?

| Startup | Date | Raised / Val. | Stated problem | Is it the *true* problem? |
|---|---|---|---|---|
| **Neo** (US) | Jul 20 | $100M | Agents deployed with no inventory or control | ✅ Most obviously true & already-accrued — ⚠️ may be a feature incumbents absorb |
| **Walden Robotics** (US) | Jul 15 | $300M / $1.1B | Per-task integration cost blocks automation | ✅ True, best-evidenced — ⚠️ but the customer is also the investor |
| **PsiBot** (CN) | Jul 23 | ~$100M / $1.48B | Robots can't learn from the internet | ✅ True & foundational — ⚠️ priced inside a 5x surge |
| **Arrakis** (EU) | Jul 22 | $38M / $140M | Industrial AI dies in the last mile | ✅ True diagnosis — ❓ may be services, not product |
| **Enigma** (IL) | Jul 27 | $71M | Robot stacks are fragmented islands | ⚠️ Real but historically brutal; demo ≠ deployment |
| **NewCore** (US) | Jul | $66M | Agents have no corporate identity | ✅ True, but a *slice* of Neo's problem |

### Three patterns worth keeping

1. **The center of gravity moved from models to consequences.** Not one launch in
   this window is a frontier-model company. They are all about **what happens
   after** deployment: robots that must survive a real factory, agents that must
   be governed, pilots that must reach production. That's what a maturing
   platform shift looks like — and it's a real change from the July 10 edition,
   which was still mostly about model and chip economics.

2. **The clearest problem and the weakest moat are the same company.** Neo's
   problem is the least deniable one here — and precisely because of that, it sits
   directly in the path of every large security vendor. Obviousness of problem is
   **not** evidence of defensibility; often it's the opposite.

3. **The old tell held again, in both directions.** Last edition's rule was: when
   a launch leads with its valuation instead of its problem, that's the tell. This
   window supplies the clean control group — **Walden led with a working
   deployment** at Toyota; **Arrakis led with a $140M post-money at seven months
   old and no named production customer.** Same sector-level thesis, opposite
   quality of evidence. Prefer the one with a customer, and discount the one whose
   only customer is its investor.

---

### Sources

**US / Europe**
- [The Robot Report — Walden Robotics launches at $1.1B valuation](https://www.therobotreport.com/walden-robotics-launches-1-1b-valuation-general-purpose-robots/)
- [Businesswire — Walden Robotics launches with $300 million](https://www.businesswire.com/news/home/20260715089377/en/Walden-Robotics-Launches-with-$300-Million-to-Put-General-Purpose-Robots-to-Work-Today)
- [Bloomberg — Toyota-backed Walden comes out of stealth at $1.1B](https://www.bloomberg.com/news/articles/2026-07-15/toyota-backed-robotics-startup-walden-launches-with-1-1-billion-valuation)
- [GlobeNewswire — Neo launches with $100M to secure AI software](https://www.globenewswire.com/news-release/2026/07/20/3329638/0/en/neo-launches-with-100m-to-secure-ai-software-across-the-enterprise.html)
- [TNW — Neo exits stealth with $100M from a16z and Bessemer](https://thenextweb.com/news/neo-security-100m-agentic-ai-control-layer)
- [eWeek — Neo launches as AI agents test enterprise identity controls](https://www.eweek.com/news/neo-ai-agent-security/)
- [Fortune — Arrakis emerges from stealth with $38 million](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [TNW — Arrakis brings AI to factories and supply chains](https://thenextweb.com/news/arrakis-ai-startup-38-million-stealth-industrial)
- [Calcalist — Enigma emerges from stealth with $71M seed](https://www.calcalistech.com/ctechnews/article/h1tdxjhrgx)
- [Startup Fortune — Enigma, the intelligence layer for every robot](https://startupfortune.com/enigma-emerges-from-stealth-with-71-million-to-build-the-intelligence-layer-for-every-robot-on-earth/)

**China**
- [Bloomberg — China's Psibot hits $1.48B valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [TNW — Psibot hits $1.48bn betting on 'world models'](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [TechTimes — Chery bets on Psibot's VLA platform](https://www.techtimes.com/articles/321342/20260723/chery-bets-psibots-vla-platform-china-births-another-embodied-ai-unicorn.htm)
- [Crunchbase News — Embodied AI fuels record robotics funding in China](https://news.crunchbase.com/robotics/embodied-ai-fuels-record-funding-china-ipo-momentum-builds/)
- [BigGo Finance — China's embodied AI raises $15.5B in H1, elimination round looms](https://finance.biggo.com/news/2b9d5e8e-8e2b-4f43-aabb-14b0472da566)
- [36Kr — 20 billion yuan into embodied AI in two months](https://eu.36kr.com/en/p/3716564621489796)

**Context**
- [The CODEW — Startup funding watch, July 27, 2026](https://www.thecodew.com/2026/07/startup-funding-watch-july-27-2026.html)
- [Yahoo Finance — Baseten raises $1.5B for AI inference](https://finance.yahoo.com/technology/ai/articles/baseten-raises-1-5-billion-130000555.html) *(June 22 — prior window, included as inference-layer context)*

---

*Note on dating: several July roundups list **Rhoda AI** ($450M Series A,
FutureVision, video-predictive control) as a July launch. Its press release is
dated **March 10, 2026**, so it is excluded from this edition as not-new.*
