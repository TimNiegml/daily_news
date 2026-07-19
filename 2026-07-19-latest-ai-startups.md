# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-19*

This edition tracks the freshest AI startups making noise in the US and China
since the July 10 update. As before, each entry summarizes the problem the
startup claims to solve, then does the harder deep dive: **is that the *true*
problem — the real, durable one — or a narrative built for the funding cycle?**

---

## 🇺🇸 United States

### 1. Rhoda AI — training robots from internet-scale video

**What's new:** Rhoda exited stealth (announced 2026-03-10, but surfacing in the
current "latest launches" roundups) with a **$450M Series A at a ~$1.7B
valuation** (Khosla-backed), unveiling **FutureVision** and its **Direct Video
Action (DVA)** architecture. The robot continuously observes its environment,
**predicts the future as video**, converts those predictions into actions,
executes, and re-observes — a closed loop running every few hundred milliseconds.

**Stated problem:** Robots work in controlled lab demos but fail to generalize to
messy, real-world manufacturing and logistics. Rhoda's thesis: pretrain on
internet-scale video, then use closed-loop video-predictive control to get
physics-aware behavior that adapts in real time — "bringing robots out of the lab."

**Deep dive — is it the true problem?**
- **Real part:** The sim-to-real / generalization gap in robotics is a genuine,
  decade-old bottleneck. Data scarcity is the core constraint, and "learn from
  the ocean of internet video instead of teleoperated demos" attacks it at the
  right layer. The pain is true and durable.
- **The catch:** "Predict the future as a video frame, then act on it" is an
  **unproven control paradigm at production scale**. Video prediction is
  compute-heavy and latency-sensitive; passive internet video rarely captures the
  *contact forces* and proprioception that contact-rich manipulation depends on.
  Whether pixel-space prediction transfers to reliable torque-level control is the
  open scientific question the $450M is buying down.
- **Verdict:** The problem (robots can't generalize) is **true and important**.
  The *method* (video-as-control) is a high-variance research bet, not yet a
  validated product. Real problem, speculative solution.

### 2. Legal & compliance automation goes vertical

- **Harvey AI** — **$200M Series C at ~$2.1B**. Problem: automate legal
  drafting/research. Real, well-monetized pain (billable hours are expensive), but
  now a crowded, model-dependent layer — the moat is workflow lock-in, not IP.
- **Norm AI** — **$120M at ~$1.2B** to automate regulatory compliance. This is a
  *truer* narrow problem than generic "legal AI": compliance is rules-heavy,
  auditable, and high-cost-of-error — a good fit for agents with verifiable output.

### 3. Enterprise workflow automation

- **Core Automation** — **$100M seed** for automating complex business workflows.
  A large, real market, but "AI automates your workflows" is the single most
  crowded pitch of 2026; the true problem is less *whether* to automate than
  *reliability and trust* in autonomous execution — the part nobody has nailed.

---

## 🇨🇳 China

### 1. PixVerse / AIsphere — AI video, pivoting to "interactive worlds"

**What's new (freshest item this cycle):** On **July 13–15**, video-generation
startup **PixVerse (AIsphere / 爱诗科技)** closed a **$439M Series C extension**
(Alibaba-led; total round ~2.98B yuan), pushing its **valuation past $2B**. The
stated new direction: **interactive world models and AI game engines** — notably
framed as filling space "after Sora exits the market."

**Stated problem:** Democratize high-quality video generation, then move up the
stack to *interactive*, controllable generated worlds (games, real-time media).

**Deep dive — is it the true problem?**
- **The tell:** Reporting notes PixVerse's **revenue is roughly one-tenth of its
  top rival's**, yet the valuation crossed $2B — valuation is running well ahead
  of the business. And the headline problem *shifted mid-round* from "video
  generation" to "interactive world models / game engines."
- **Why that matters:** Base text-to-video is **commoditizing fast** (open models,
  giant incumbents, Alibaba's own Wan). When a startup's pitch pivots to a
  buzzier, less-proven frontier the moment its core market gets crowded, the pivot
  is usually chasing narrative headroom, not a validated new pain point.
- **Verdict:** "People want to generate video" is real but **increasingly
  commodity**. "Interactive world models" is a genuine hard problem, but PixVerse
  is *asserting* leadership there, not yet demonstrating it. **Valuation
  outpacing evidence** — treat the world-model story as narrative-stage.

### 2. DeepSeek — first external round now closed

**What's new:** DeepSeek's long-rumored first external raise is landing:
reports of a **completed ~$7.4B round at a >$50B post-money** (Tencent, CATL,
China's National AI Industry Investment Fund), alongside separate reports of a
**$1.5B raise at ~$71B** and a **planned China IPO in 2027**.

**Deep dive — is it the true problem?** DeepSeek's real contribution remains
**efficiency** — frontier-competitive models at a fraction of training/inference
cost. That attacks the industry's most economically unsustainable habit
(brute-force scaling), which makes it the **most defensible thesis** in this
list. The open risk is unchanged: once well-funded rivals absorb the efficiency
techniques, does the lead compress? State backing and an IPO path suggest the
bet is now as much *strategic/national* as it is technical.

### 3. StepFun — foundational model scale-up

- **StepFun (阶跃星辰)** — reportedly **~$2.5B** raised. A capable multimodal
  foundation-model player, but competing in the most capital-intensive, most
  crowded layer; the true differentiator (product/distribution) is still unproven.

---

## Bottom line: which "problems" are the true ones?

| Startup | Stated problem | Is it the *true* problem? |
|---|---|---|
| **Rhoda AI** 🇺🇸 | Robots can't generalize past the lab | ✅ Real problem, ⚠️ unproven video-as-control method |
| **Norm AI** 🇺🇸 | Automate regulatory compliance | ✅ Narrow, verifiable, well-fit to agents |
| **Harvey / Core** 🇺🇸 | Automate legal / workflows | ⚠️ Real but crowded; moat is trust, not IP |
| **PixVerse/AIsphere** 🇨🇳 | Video gen → interactive worlds | ⚠️ Base commoditizing; world-model story is narrative |
| **DeepSeek** 🇨🇳 | AI scaling is economically unsustainable | ✅ Strongest, most defensible thesis (now strategic) |
| **StepFun** 🇨🇳 | Frontier multimodal model | ⚠️ Crowded, capital-intensive, moat unproven |

**Pattern (continuing from July 10):** The most durable problems are still the
**unglamorous, quantifiable** ones — **efficiency** (DeepSeek) and **verifiable
narrow automation** (Norm AI). The freshest, splashiest launches lean hardest on
narrative: **Rhoda** bets $450M on an *unvalidated control paradigm*, and
**PixVerse** raises at $2B+ while pivoting its own problem statement from a
commoditizing market to an unproven "world model" frontier. The tell is
unchanged — **when the launch leads with a valuation or a buzzier reframing
instead of a validated, narrow pain point, that's the signal to discount.**

---

### Sources
- [TechCrunch — Almost 90 new unicorns minted in 2026](https://techcrunch.com/2026/07/05/almost-40-new-unicorns-have-been-minted-so-far-this-year-here-they-are/)
- [Tech Startups — Funding Roundup, July 7 2026](https://techstartups.com/2026/07/07/venture-capital-startup-funding-roundup-july-7-2026/)
- [AI Agent Startup Funding, July 2026](https://aifunding.me/insights/ai-agent-funding-july-2026)
- [BusinessWire — Rhoda AI exits stealth with $450M Series A](https://www.businesswire.com/news/home/20260310715139/en/Rhoda-AI-Exits-Stealth-with-$450-Million-Series-A-to-Bring-Robots-Out-of-the-Lab-and-Into-the-Real-World)
- [The Robot Report — Rhoda AI trains robots from video](https://www.therobotreport.com/rhoda-ai-exits-stealth-with-450m-to-train-robots-from-video/)
- [TFN — Khosla-backed Rhoda raises $450M at $1.7B](https://techfundingnews.com/rhoda-ai-450m-series-a-stealth-exit-robotics/)
- [TechCrunch — PixVerse raises $439M, valuation past $2B](https://techcrunch.com/2026/07/13/video-generation-startup-pixverse-raises-439m-valuation-soars-past-2b/)
- [Caixin Global — Alibaba leads $439M round for AIsphere](https://www.caixinglobal.com/2026-07-15/alibaba-leads-439-million-funding-round-for-ai-video-startup-aisphere-102464241.html)
- [BigGo Finance — AIsphere valuation tops $2B, revenue 1/10 of rival](https://finance.biggo.com/news/e088bc88-ab71-4e9e-a2b8-8a40ab1e474f)
- [Crunchbase News — China & AI lead Asia funding to multiyear peak, Q2 2026](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
- [Caproasia — DeepSeek in talks: $1.5B at $71B, IPO 2027](https://www.caproasia.com/2026/07/15/china-ai-startup-deepseek-in-talks-to-raise-1-5-billion-funding-at-71-billion-valuation-plans-china-ipo-in-2027-deepseek-ai-model-built-with-6-million-funding-founded-in-2023-invested-solely/)
- [beststartup.asia — DeepSeek $7.4B funding, 2026](https://beststartup.asia/deepseek-funding-2026/)
