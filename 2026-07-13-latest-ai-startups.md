# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-13*

Same lens as always: take the freshest AI startups making noise in the US and
China, state the problem each *claims* to solve, then do the harder deep dive —
**is that the true, durable problem, or a narrative shaped for the funding
cycle?** This edition follows on from 2026-07-10 and picks up what's new since.

---

## 🇺🇸 United States

### 1. Odyssey — world models beyond the chatbot *(the freshest headline)*

**What's new:** Odyssey (founded 2023, team stacked with autonomous-vehicle
veterans) closed a **$310M Series B at a ~$1.45B valuation**, led by Natural
Capital with **Amazon, GV, AMD Ventures, IQT, and EQT** in. It just led the
week's largest funding rounds. Recent tech: *Odyssey-2 Max* (physics-accurate
world simulation) and *Starchild-1*, a real-time multimodal world model.

**Stated problem:** LLMs manipulate *text*; they have no grounded model of how
people, objects, and environments actually behave. Odyssey builds **world
models** — AI that simulates physical reality accurately enough that robots,
autonomous systems, and agents can be trained in synthetic environments and
**transfer to the real world without needing oceans of real-world data.**

**Deep dive — is it the true problem?**
- **Real part:** The data wall is genuine. Physical-world data (robotics,
  driving, manipulation) is scarce, expensive, and dangerous to collect. If a
  simulator is physically faithful enough for zero-shot transfer, it collapses
  the single biggest cost in embodied AI. That's a *true* bottleneck, and the
  AV-veteran team has felt exactly this pain.
- **The catch:** "Physically accurate enough to transfer" is doing enormous
  work. The graveyard of robotics is full of sim-to-real gaps. The problem is
  real; whether *their* fidelity clears the transfer bar for paying customers is
  the unproven leap. A $1.45B valuation prices in that it does.
- **Verdict:** Problem is **true and durable**. The risk is execution/fidelity,
  not narrative — a healthier profile than a valuation-first launch.

### 2. Norm AI — agents for legal & compliance

**What's new:** **$120M at a ~$1.2B valuation** (July 7) to automate legal and
compliance work with AI agents.

**Stated problem:** Regulatory/compliance review is high-stakes, expensive, and
bottlenecked on scarce human experts. Encode regulations as agents that check
work continuously instead of via periodic manual review.

**Deep dive:** The true problem here is **liability, not labor**. Automating
compliance is only valuable if someone will *stand behind the output* when a
regulator disagrees. The durable moat is trust, auditability, and
accountability — not model quality. Real problem, but the hard part is the part
that isn't AI. Watch whether customers let it *decide* vs. merely *draft*.

### 3. Ent.AI — securing the agents themselves

**What's new:** Emerged from stealth with **$100M seed** (led by Decibel),
founded by ex-RiskIQ and Microsoft Security Copilot people. AI-powered workspace
security that analyzes **user *and* AI-agent behavior in real time.**

**Deep dive:** This is one of the more *quietly true* problems on the list. As
agents get write-access to real systems, "an agent did something it shouldn't"
becomes a first-class security surface with no incumbent owner. The pain is
downstream and inevitable rather than hyped — the strongest kind. Risk: it's
early enough that the threat model is still partly theoretical.

### 4. Together AI — the picks-and-shovels round
**$800M Series C at an $8.3B post-money** (led by Aramco Ventures) for AI
inference/training infrastructure. Not a new problem — the *arms-dealer* thesis
(sell compute to everyone, stay model-agnostic) — but a durable, unglamorous one.

---

## 🇨🇳 China

### 1. Kling AI — generative video as a real *business* *(freshest China deal)*

**What's new:** Kling AI raised **$2.8B at a ~$15B pre-money valuation** (July 3),
backed by **Alibaba, Tencent, and Baidu** together. Crucially: an **~$500M
annualized run-rate** as of Q1 2026, with **~75% of revenue from overseas.**

**Stated problem:** High-quality video generation for creators/marketers/studios
at a fraction of production cost.

**Deep dive — is it the true problem?** The stated problem (cheap good video) is
crowded and commoditizing fast. The *true* thing being tested is whether a
Chinese AI product can build a **globally monetizing consumer/prosumer business**
— and the 75%-overseas revenue mix is the real signal, not the model. That mix
is also the risk: it exposes Kling to export-control, app-store, and
geopolitical friction that model quality can't fix. Real business, geopolitical
moat and geopolitical fragility at once.

### 2. DeepSeek — the raise is now real ($7.4B)

**What's new (update from 07-10):** The round we flagged as "preparing" has
**closed: ~$7.4B, post-money above $50B**, led by **Tencent and CATL** with
China's National AI Industry Investment Fund co-investing — now the **most
valuable Chinese AI startup.**

**Deep dive:** Thesis unchanged and still the most defensible on this list:
**efficiency** — competitive models at a fraction of the training/inference
cost. Brute-force scaling is economically unsustainable, and DeepSeek attacks
exactly that. The CATL (battery/energy giant) participation is a tell that the
real long-run constraint is **power and cost per token**, not parameters. Open
question stays the same: does an efficiency lead survive rivals copying it?

### 3. Moonshot AI — context
Still reportedly seeking up to **$2B at ~$30B**, ARR ~$200M (April). The
monetization story from the 07-10 edition holds; no closed round yet.

---

## Bottom line: which "problems" are the true ones?

| Startup | Stated problem | Is it the *true* problem? |
|---|---|---|
| **Odyssey** (US) | LLMs lack a grounded model of physical reality | ✅ True & durable; risk is sim-to-real fidelity, not narrative |
| **Norm AI** (US) | Compliance review is bottlenecked on experts | ✅ Real, but the moat is *liability/trust*, not AI |
| **Ent.AI** (US) | Agents are a new, unowned security surface | ✅ Quietly one of the truest; downstream & inevitable |
| **Together AI** (US) | Everyone needs model-agnostic compute | ✅ Durable arms-dealer thesis; low variance |
| **Kling AI** (CN) | Cheap high-quality video generation | ⚠️ Commoditizing; *true* test is global monetization |
| **DeepSeek** (CN) | AI scaling is economically unsustainable | ✅ Strongest, most defensible; now capitalized |

**Pattern this week:** the center of gravity moved from *models* to **grounded /
embodied AI** (Odyssey world models), **agent-adjacent infrastructure** (Ent.AI
securing agents, Norm AI acting through them), and **efficiency/energy**
(DeepSeek + CATL). The most defensible problems are the ones that are true
*downstream* of the current hype — the cost of physical data, the security of
autonomous agents, the price of a token — not the ones that lead with the
valuation. When the launch leads with the model demo, ask what happens the day
the model is commoditized; the durable startups here already have an answer.

---

### Sources
- [Yahoo Finance — AI world model startup Odyssey lands $310M Series B](https://finance.yahoo.com/technology/ai/articles/ai-world-model-startup-odyssey-110057405.html)
- [TechCrunch — Odyssey nabs $1.45B valuation, backed by Amazon](https://techcrunch.com/2026/06/17/world-model-maker-odyssey-nabs-1-45b-valuation-backed-by-amazon-and-other-big-names/)
- [Crunchbase News — Week's biggest rounds: Odyssey leads with $310M](https://news.crunchbase.com/venture/biggest-funding-rounds-cybersecurity-defense-startup-ai-odyssey-leads/)
- [Tech Startups — VC & Startup Funding Roundup, Jul 7 2026 (Norm AI, Together AI)](https://techstartups.com/2026/07/07/venture-capital-startup-funding-roundup-july-7-2026/)
- [Crescendo — Latest AI VC investment deals 2026 (Ent.AI)](https://www.crescendo.ai/news/latest-vc-investment-deals-in-ai-startups)
- [Tech Startups — Kling AI raises $2.8B at $15B valuation](https://techstartups.com/2026/07/03/kling-ai-raises-2-8b-at-15b-valuation-with-backing-from-alibaba-tencent-and-baidu/)
- [beststartup.asia — DeepSeek funding 2026: $7.4B round](https://beststartup.asia/deepseek-funding-2026/)
- [The Daily Caller — DeepSeek now most valuable Chinese AI startup](https://dailycaller.com/2026/06/16/deepseek-chinese-startup/)
- [The Japan Times — Moonshot AI seeks $30B value](https://www.japantimes.co.jp/business/2026/06/08/tech/china-moonshot-ai-funding/)
