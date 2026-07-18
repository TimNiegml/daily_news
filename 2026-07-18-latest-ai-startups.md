# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-18*

This edition tracks the AI startups that made the biggest noise in the **week of
July 7–15, 2026** across the US and China. For each, we summarize the problem it
claims to solve — then do the harder deep dive: **is that the *true* problem, the
real and durable one, or a story shaped to fit the funding cycle?**

> Continuity note: last week's edition (2026-07-10) flagged **DeepSeek** as
> "preparing its first external round." That round has now **closed** — see below.

---

## 🇺🇸 United States

### 1. Chai Discovery — AI that *designs* molecules, not just predicts them

**What's new:** Chai Discovery announced a **$400M Series C on July 13–14, 2026**
at a **~$3.8B valuation** (led by Index Ventures, with Kleiner Perkins, Sequoia,
Dimension; OpenAI, Thrive, and Menlo also in). It's the company's **third raise in
under a year**, taking total funding above **$600M** and roughly tripling its
valuation from seven months ago.

**Stated problem:** Pre-clinical drug discovery is slow, expensive, and largely
trial-and-error. Chai builds foundation models (Chai-3, following Chai-2) that
**predict and then *reprogram* molecular interactions** — including **zero-shot,
de novo antibody design** — and puts them in the hands of scientists at Lilly,
Pfizer, and Novartis.

**Deep dive — is it the true problem?**
- **Real part:** The bottleneck is genuine and enormous. ~90% of drug candidates
  fail in clinical trials, much of it traceable to weak targets and poor binding
  chosen upstream. If a model reliably raises hit-rate and binding affinity
  *before* the wet lab, that compounds through the most expensive pipeline in the
  economy. Chai-2's reported **double-digit experimental success rates** for de
  novo antibodies are a concrete, lab-validated signal — not a benchmark score.
- **The catch:** The *true* problem in this space isn't "predict structure" (the
  field crowded in behind AlphaFold); it's **does the designed molecule survive
  the clinic?** — a signal that takes *years* to read out. Chai is being valued on
  the *promise* of clinical translation while the evidence is still pre-clinical.
  Big-pharma logos are distribution, not yet proof of durable outcomes.
- **Verdict:** The problem (discovery is the costly, failure-dense front end) is
  **true and durable**. The open question is whether Chai's edge is a **real
  translational moat** or an early lead that erodes as rivals (and pharma's own
  labs) close the gap. Strong thesis; the proof is on a multi-year clock.

### 2. Neko Health — AI full-body scans for *preventive* medicine

**What's new:** Daniel Ek's (Spotify) **Neko Health** closed a **$700M Series C on
July 15, 2026** at a **~$7B valuation** (led by Lightspeed, co-led by O.G. Venture
Partners), funding its **first US clinic (New York)**. Over **100,000 scans** done;
**350,000+** on the waitlist/booked.

**Stated problem:** Healthcare is reactive — we treat disease after symptoms
appear. Neko's **60-minute, radiation-free full-body scan** (millions of sensor
data points + bloodwork) aims to catch metabolic, cardiovascular, skin, and
pre-diabetes risk *early*, shifting spend from treatment to prevention.

**Deep dive — is it the true problem?**
- **Real part:** Late detection is a true, expensive failure mode, and a
  standardized data-rich scan is a plausible way to generate the longitudinal
  dataset preventive medicine has always lacked.
- **The catch:** Whole-body screening of *asymptomatic* people is medicine's
  classic **overdiagnosis** trap — incidental findings trigger anxiety, follow-up
  scans, and biopsies for things that would never have caused harm. The unproven
  claim isn't "we can measure a lot"; it's **"early detection at population scale
  improves outcomes without net harm."** That requires outcome studies Neko
  hasn't yet published, and a celebrity-investor waitlist doesn't substitute for
  them.
- **Verdict:** The problem (reactive care) is **real**, but the specific solution
  sits on a **contested clinical premise**. Watch for outcome data, not scan
  counts — the scan count is the narrative; the outcomes are the truth test.

### 3. Norm AI — "agentic law" for compliance

**What's new:** Legal-AI startup **Norm AI** raised a **$120M Series C on July 7,
2026** at a **$1.2B (unicorn) valuation**, led by Khosla (Blackstone, Bain Capital
Ventures, Coatue, Vanguard participating).

**Stated problem:** Regulatory compliance is manual, slow, and doesn't scale — and
it's about to get worse as *other* AI agents start taking actions that must stay
inside the rules. Norm builds agents that interpret regulations, monitor
compliance in real time, and **govern how other AI systems behave** (e.g., a
compliance agent for Microsoft 365 Copilot).

**Deep dive — is it the true problem?** The near-term pain (automate expensive
compliance review) is real but crowded. The **more interesting, durable** thesis
is the second one: as enterprises deploy autonomous agents, **someone has to be
the rules-enforcement layer on top of them.** That's a genuine emerging problem —
*if* regulated buyers trust an AI to police AI. The risk is that "agent governs
agent" is exactly the setting where a hallucinated interpretation is most
dangerous, so the moat is **provable reliability and auditability**, not model
cleverness.

---

## 🇨🇳 China

### 1. DeepSeek — the first external round is now *closed* (~$52B)

**What's new (update):** DeepSeek's maiden external raise has **closed at ~50B yuan
(~$7.4B)** for a **post-money valuation of ~$52B** — surfaced via a **mid-July
disclosure** by a listed indirect investor (Anhui Korrun). Backers include
**Tencent (~10B yuan), CATL (~5B yuan), NetEase, JD.com** and China's national AI
fund; founder **Liang Wenfeng contributed ~20B yuan** himself.

**Stated problem:** The same thesis we flagged last week — **brute-force scaling is
economically unsustainable** — but now capitalized to go **global** against OpenAI
and Anthropic.

**Deep dive — is it the true problem?** Efficiency remains the **most defensible
thesis in this list**: competitive models at a fraction of the compute cost is a
real, structural advantage, sharpened by chip-export limits that *force*
efficiency. What the new capital changes is the *question*: it's no longer "can
they build efficient models" (proven) but **"can a cost-efficiency lead survive
global distribution, trust, and rivals copying the techniques?"** The **CATL**
backing is the tell — this is now a **state-and-industry-backed national champion**
play, so the moat is as much geopolitical and capital-structural as technical.

### 2. AIsphere / PixVerse — AI video toward "interactive world models"

**What's new:** Alibaba **led a Series C extension for AIsphere** (maker of
**PixVerse**) on **~July 14–15, 2026**, bringing the round to **2.98B yuan
(~$439M)** and valuation **above $2B**. PixVerse claims **100M+ users across 175+
countries**; founder Wang Changhu is ex-MSRA/ByteDance.

**Stated problem:** Move AI video from clip generation toward **interactive world
models / AI game engines** — a land-grab as rivals reposition (reports note this
push comes *after Sora exited the market*).

**Deep dive — is it the true problem?** Here the tell is loud: **revenue is
reportedly ~1/10 of its top rival's** despite the big user number and valuation.
The *stated* problem (better/interactive generative video) is real and hot, but
the **true** business problem AIsphere hasn't answered is **monetization** — huge
free-user reach that doesn't convert is a cost center, not a moat. The Alibaba
check is strategic (Chinese giants racing to own world-model infra), which can
prop up valuation ahead of a proven business. **Narrative running ahead of unit
economics.**

---

## Bottom line: which "problems" are the true ones?

| Startup | Stated problem | Is it the *true* problem? |
|---|---|---|
| **Chai Discovery** 🇺🇸 | Drug discovery's costly front end | ✅ Real & durable; ⏳ clinical translation unproven (multi-year clock) |
| **Neko Health** 🇺🇸 | Care is reactive, not preventive | ✅ Real problem, ⚠️ overdiagnosis premise unproven — watch *outcomes*, not scans |
| **Norm AI** 🇺🇸 | Compliance won't scale (esp. for AI agents) | ✅ "Govern the agents" is the durable thesis; moat = auditability/trust |
| **DeepSeek** 🇨🇳 | Scaling is economically unsustainable | ✅ Strongest thesis; now a state-backed national champion |
| **AIsphere/PixVerse** 🇨🇳 | Interactive AI video / world models | ⚠️ Real tech, but revenue ~1/10 of rival — monetization unsolved |

**Pattern this week:** The most defensible problems are the **quantifiable,
compounding** ones — discovery-stage drug failure (Chai) and compute efficiency
(DeepSeek). The softest are where the **headline metric isn't the value metric**:
Neko leads with *scan counts* (not outcomes), PixVerse with *user counts* (not
revenue). The old tell holds — **when a launch leads with a number that isn't the
number that proves the business, that's usually the tell.** A new tell this week:
**strategic-investor checks** (CATL behind DeepSeek, Alibaba behind PixSphere) can
sustain a valuation well ahead of a validated, narrow pain point.

---

### Sources
- [FierceBiotech — Chai's $400M Series C (Lilly, Novartis, Pfizer)](https://www.fiercebiotech.com/biotech/chai-brews-400m-series-c-fuel-ai-used-lilly-novartis-and-pfizer)
- [Endpoints — Chai gets $400M, tripling valuation](https://endpoints.news/chai-discovery-gets-400m-tripling-valuation-from-seven-months-ago/)
- [SiliconANGLE — Chai's AI-designed antibodies reach Big Pharma](https://siliconangle.com/2026/07/14/chai-discovery-nabs-400m-series-c-ai-designed-antibodies-reach-big-pharma/)
- [TechCrunch — Neko Health raises another $700M](https://techcrunch.com/2026/07/15/daniel-eks-body-scanning-startup-neko-health-raises-another-700m/)
- [Axios — Neko Health raises $700M at $7B valuation](https://www.axios.com/pro/health-tech-deals/2026/07/15/neko-health-raises-700m-series-c)
- [TechCrunch — Norm AI raises $120M, hits unicorn valuation](https://techcrunch.com/2026/07/07/ai-law-startup-norm-raises-120m-hits-unicorn-valuation/)
- [PR Newswire — Norm AI $120M at $1.2B, "full-stack model for legal AI"](https://www.prnewswire.com/news-releases/norm-ai-raises-120-million-at-a-1-2-billion-valuation-led-by-khosla-ventures-to-deliver-the-full-stack-model-for-legal-ai-302819152.html)
- [Caixin Global — DeepSeek reaches $52B valuation (Tencent, CATL)](https://www.caixinglobal.com/2026-07-17/deepseek-reaches-52-billion-valuation-in-round-backed-by-tencent-catl-102465358.html)
- [CryptoBriefing — DeepSeek raises $7.4B in first external round](https://cryptobriefing.com/deepseek-raises-7b-challenge-openai-anthropic/)
- [Caixin Global — Alibaba leads $439M round for AI video startup AIsphere](https://www.caixinglobal.com/2026-07-15/alibaba-leads-439-million-funding-round-for-ai-video-startup-aisphere-102464241.html)
- [BigGo Finance — AIsphere $2B+ valuation, revenue ~1/10 of top rival](https://finance.biggo.com/news/e088bc88-ab71-4e9e-a2b8-8a40ab1e474f)
