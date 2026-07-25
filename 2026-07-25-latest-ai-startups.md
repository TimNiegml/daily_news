# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-25*

This edition tracks the **freshest** AI startups making noise this week in the US
and China, summarizes the problem each claims to solve, and then does the harder
part: a deep dive on whether that is the **true** problem — the real, durable one
— or a narrative shaped for the funding cycle.

The headline this week is on the China side: an embodied-AI company just became
the *latest* startup to cross into unicorn-plus territory, days ago.

---

## 🇨🇳 China

### 1. PsiBot (Lingchu Intelligence) — the newest AI unicorn (this week)

**What's new:** On **July 23, 2026**, Bloomberg reported **PsiBot** (灵初智能,
Lingchu Intelligence) hitting a **~$1.48B valuation** while closing on close to
**$100M** of new financing, led by carmaker **Chery Automobile** with sensor-maker
**Lens Technology** participating. Its pitch centers on **"world models"** for
humanoid robots — a VLA (vision-language-action) platform.

**Stated problem:** General-purpose humanoid robots can't yet operate reliably in
the messy physical world. PsiBot's answer is a world-model/VLA approach: give the
robot an internal predictive model of physics and interaction so it can perceive,
plan, and act autonomously rather than run scripted motions.

**Deep dive — is it the true problem?**
- **Real part:** The bottleneck for humanoids is genuinely **autonomy and
  dexterity**, not hardware. Independent reporting this same week (People's Daily,
  CNN's rental-market piece) says Chinese humanoids "lack precision and dexterity"
  and "remain far from fully autonomous machines capable of perceiving and
  responding in real time" — they can do a single process but can't run a whole
  production flow unsupervised. So PsiBot is pointing at a *real* wall.
- **The catch:** "World models" is doing heavy lifting as a narrative. The gap
  between a compelling demo and a robot that survives an unstructured factory
  shift is exactly where every humanoid startup stalls. A $1.48B valuation on a
  pre-mass-deployment world-model thesis is a bet on a research direction, not a
  proven product. The Chery-led round also signals an **automotive-manufacturing
  customer of one** as the near-term reality, not open-world generality.
- **Verdict:** The problem (autonomy is the humanoid bottleneck) is **true**. The
  solution ("world models solve it now") is **narrative-stage** — the most
  fashionable framing in embodied AI, priced ahead of evidence.

### 2. Kimi K3 (Moonshot AI) — a launch that broke its own capacity

**What's new:** Moonshot released **Kimi K3**, a **2.8-trillion-parameter,
open-weight** model, on **July 16, 2026**. Within ~48 hours it **paused new
subscriptions** because GPU capacity hit its limit under demand — a launch so
successful it became a supply story (and rattled US observers; CNN ran an
explainer on why).

**Stated problem:** Deliver a frontier, long-context (~1M), *open-weight* model
that rivals US closed models — and actually serve it at scale.

**Deep dive — is it the true problem?** The *model-quality* problem is real but
crowded. The **true, revealed** problem this week is **compute supply under export
controls**: K3 didn't stall on quality, it stalled on GPUs. That's the durable
Chinese-AI constraint — and it turned political fast, with US officials alleging
Moonshot ran a distillation pipeline against a US model using restricted chips
routed through Thailand, and floating Entity List action. **Real problem: serving
frontier models is now a compute-access and geopolitics problem, not just a
research one.**

### 3. Kling AI (Kuaishou) — capital, not a new problem

**What's new:** A **$2.8B** financing (Alibaba, Tencent participating) valued
Kuaishou's **Kling AI** video generator at ~**$15B** (July 2, 2026).

**Deep dive:** This is a *scaling-the-leader* round, not a new thesis. The
problem (generative video at consumer scale) is validated; the question is margins
and compute cost, not product-market fit.

---

## 🇺🇸 United States

### 1. Chai Discovery — $400M for AI molecular design (this week)

**What's new:** On **July 13, 2026**, **Chai Discovery** announced a **$400M
Series C** (Index Ventures, Kleiner Perkins, Sequoia, Dimension; with Bain,
Thrive, and **OpenAI** co-investing). It already has deals with **Lilly, Pfizer,
and Novartis**.

**Stated problem:** Better, faster therapeutics for **"hard-to-drug" and
"undruggable"** targets — by predicting and *reprogramming* molecular
interactions (Chai-1 for structure prediction, Chai-2 for generative antibody
design).

**Deep dive — is it the true problem?**
- **Real part:** This is arguably the **most-validated problem** in the batch.
  "Undruggable targets" is a real, decades-old wall in pharma, and the moat is
  concrete: **paying pharma partners already using the models**, not a promise.
  Revenue-backed, not narrative-backed.
- **The catch:** In-silico design accuracy ≠ **clinical success**. A designed
  antibody that binds in a benchmark still has to survive the years-long attrition
  of the clinic. The true test isn't the model's F1 score; it's whether a
  Chai-designed molecule becomes an approved drug. That evidence doesn't exist yet.
- **Verdict:** **True problem, real traction** — the strongest US entry — but the
  ultimate proof point is still years out in trials, not in the model card.

### 2. Rhoda AI — video-trained robots (note the date caveat)

**What's new:** **Rhoda AI** exited stealth with a **$450M Series A** (Khosla-
backed, ~$1.7B valuation) around **FutureVision**, training robots from
**internet-scale video** via a "Direct Video Action" (DVA) model — learning a
motion/physics prior from hundreds of millions of videos so a robot needs as
little as ~10 hours of teleop data per new task. *(Caveat: primary sources date
the stealth exit to March 2026; it resurfaced in July roundups — treat as recent
but not brand-new.)*

**Deep dive:** Same true problem as PsiBot — **robot generalization** — attacked
from the opposite data source: **passive internet video** instead of expensive
teleoperation. If the video prior really transfers to real actuators, the
data-cost problem (teleop doesn't scale) is genuinely addressed. That "if" —
video-to-action transfer holding up outside curated demos — is the whole bet.

### 3. Notable smaller US rounds
- **Radical Numerics** ($50M seed, Emergence-led; Patrick Collison participating):
  automating/accelerating model architecture R&D — a real "AI-builds-AI" tooling
  problem, early evidence.
- **Auger** (Bellevue; $50M Series B, Eclipse-led): AI infrastructure.

---

## Bottom line: which "problems" are the true ones?

| Startup | Stated problem | Is it the *true* problem? |
|---|---|---|
| **PsiBot** (CN) | Humanoids need real-world autonomy | ✅ Real wall, ⚠️ "world models solve it now" is narrative-priced |
| **Kimi K3 / Moonshot** (CN) | Frontier open-weight model at scale | ✅ but the *revealed* problem is compute access + geopolitics |
| **Kling AI** (CN) | Generative video at scale | ✅ Validated; this is a scaling round, not a new thesis |
| **Chai Discovery** (US) | "Undruggable" targets | ✅ Strongest & revenue-backed, ⚠️ clinical proof still years out |
| **Rhoda AI** (US) | Robots can't generalize | ✅ Real; bet rides on video→action transfer |

**Pattern this week:** the two genuinely durable, *evidence-backed* problems are
**AI drug design** (Chai — real pharma revenue) and **robot autonomy** (PsiBot /
Rhoda — real, unsolved bottleneck). But note the tell repeating from earlier
editions: PsiBot leads with a **valuation and a buzzphrase ("world models")**
ahead of deployment, while Chai leads with **named paying customers**. When a
launch leads with its valuation and framing instead of its traction, that's still
the tell. And Kimi K3's launch quietly exposed the *real* Chinese-AI constraint of
2026 — not model quality, but **compute supply under export controls**.

---

### Sources
- [Bloomberg — China's Psibot hits $1.48B valuation (Jul 23 2026)](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [The Next Web — Psibot hits $1.48B betting on 'world models'](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [TechTimes — Chery bets on Psibot's VLA platform](https://www.techtimes.com/articles/321342/20260723/chery-bets-psibots-vla-platform-china-births-another-embodied-ai-unicorn.htm)
- [People's Daily — China's humanoid robots face their real test on the factory floor](http://en.people.cn/n3/2026/0724/c90000-20481570.html)
- [CNN — What is China's Kimi K3 and why is the US so rattled by it?](https://www.cnn.com/2026/07/23/tech/china-ai-moonshot-kimi-explainer-intl-hnk)
- [Bloomberg — Alibaba, Tencent join $2.8B funding for Kling AI](https://www.bloomberg.com/news/articles/2026-07-02/china-s-kling-ai-raises-2-billion-to-expand-ai-video-operations)
- [BusinessWire — Chai Discovery announces $400M Series C](https://www.businesswire.com/news/home/20260713849009/en/Chai-Discovery-Announces-$400M-Series-C-to-Advance-AI-Driven-Molecular-Design)
- [FierceBiotech — Chai's $400M for AI models used by Lilly, Novartis, Pfizer](https://www.fiercebiotech.com/biotech/chai-brews-400m-series-c-fuel-ai-used-lilly-novartis-and-pfizer)
- [The Robot Report — Rhoda AI exits stealth with $450M to train robots from video](https://www.therobotreport.com/rhoda-ai-exits-stealth-with-450m-to-train-robots-from-video/)
- [TechFundingNews — Khosla-backed Rhoda raises $450M at $1.7B](https://techfundingnews.com/rhoda-ai-450m-series-a-stealth-exit-robotics/)
- [Crunchbase News — China and AI lead Asia's startup funding to multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
