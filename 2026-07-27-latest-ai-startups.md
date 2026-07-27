# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-27*

This edition tracks the **freshest** AI startups making noise in the US and China
over the past two weeks, summarizes the problem each claims to solve, and then
does the harder deep dive: **is that the *true* problem — the real, durable one —
or a narrative built for the funding cycle?**

The theme this fortnight is unmistakable: the money has rotated out of pure
chatbots and into **embodied / physical AI** — robots that act in the world, and
the "brains" that drive them.

---

## 🇨🇳 China

### 1. PsiBot (Lingchu Intelligence) — the "brain," not the body

**What's new (freshest of all):** On **July 23, 2026** *(Bloomberg)*, Beijing's
PsiBot was reported to be closing **~$100M at a $1.48B valuation**, led by carmaker
**Chery** with sensor-maker **Lens Technology**. It has raised ~$300M since its
2024 founding — China's newest embodied-AI unicorn.

**Stated problem:** Robots and self-driving cars need to *perceive and act* in the
physical world, not just answer questions. PsiBot builds **world models** and
licenses a **Vision-Language-Action (VLA)** model as an *intelligence layer* to any
robot maker — deliberately **not** building the robot body itself. It gathers its
own training data with bespoke gloves and humanoids, and is piloting at a large
Chinese logistics firm and a major fibre-optic cable maker.

**Deep dive — is it the true problem?**
- **Real part:** The physical-world "brain" *is* the genuine bottleneck. Hardware
  (actuators, hands, batteries) has advanced faster than the general-purpose
  policy that decides what to do. Selling the brain to every OEM — the
  "Android-for-robots" play — is a legitimately large, unclaimed layer.
- **The catch:** The horizontal licensing thesis is **unproven at the layer they
  chose**. Robot makers increasingly want to own the policy (their differentiator),
  and VLA/world-model performance still degrades sharply outside the narrow tasks
  it was trained on. Two pilots ≠ a platform. And a round *led by a customer*
  (Chery) blurs "validated demand" with "strategic subsidy."
- **Verdict:** The problem (a general robot brain) is **true and durable**. Whether
  the *true* winning position is a **horizontal, licensable brain** — versus a
  vertically-integrated stack — is the real, still-open bet.

### 2. Context: the embodied-AI gold rush

PsiBot is, by local counts, China's **~22nd embodied-AI unicorn** — a signal in
itself. Capital is stampeding into the category faster than deployment revenue can
justify it. When a country mints two dozen billion-dollar robot-brain startups
before any has broad commercial scale, the *aggregate* bet is on a category, not on
validated unit economics.

---

## 🇺🇸 United States

### 1. Walden Robotics — general-purpose robots "to work today"

**What's new:** On **July 15, 2026**, Toyota spin-out **Walden Robotics** launched
from stealth with **$300M at a $1.1B valuation**, co-led by **Toyota** and
Deviation Capital (with NVIDIA, Boeing, Samsung Ventures, CoreWeave Ventures,
Menlo). Its wheeled-humanoid robots are **already running in production at a Toyota
plant in North America**, using **Large Behavior Models** to learn and improve
on the job.

**Stated problem:** Manufacturing tasks *change throughout the day*; today's
robots are rigid and single-purpose. Walden builds **full-stack, general-purpose
robots that keep learning while doing real work** — automotive, aerospace,
semiconductors, electronics, logistics, life sciences.

**Deep dive — is it the true problem?**
- **Real part:** Task variability on the factory floor is a *true, expensive*
  problem, and "already in production at Toyota" is the strongest evidence in this
  entire edition — real robots, real line, real work, not a demo reel.
- **The catch:** "General-purpose" is the industry's most seductive over-claim. A
  captive Toyota deployment is a favorable, high-support environment; the true test
  is **whether the same fleet generalizes to a customer who isn't also an
  investor**. Watch for *breadth of deployments*, not headcount of robots at one
  friendly plant.
- **Verdict:** Genuinely the strongest **evidence** here (in-production revenue-
  adjacent use). The open risk is that "general-purpose" quietly narrows to
  "excellent at Toyota's tasks."

### 2. Rhoda AI — training robots from internet-scale video *(recent, for contrast)*

**What's new:** Khosla-backed **Rhoda AI** exited stealth (March 2026) with **$450M
Series A at a $1.7B valuation**, unveiling **FutureVision** — a **Direct Video
Action (DVA)** model pre-trained on *hundreds of millions of videos*. It observes,
predicts the future as video, converts that to action, executes, re-observes — a
closed loop every few hundred milliseconds.

**Deep dive:** The stated problem — "bring robots out of the lab into the real
world" — is real, but Rhoda's *specific* bet is sharper: **can internet video
substitute for expensive real-robot data?** If video priors transfer to control,
the data-cost problem (robotics' true chokepoint) cracks open. If they don't,
it's a beautiful architecture short on grounding. This is the **most falsifiable —
and therefore most honest — thesis** in the batch.

---

## Bottom line: which "problems" are the true ones?

| Startup | Country | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **PsiBot** | 🇨🇳 | Robots need a general "brain" (VLA/world model) | ✅ Real problem, ⚠️ horizontal-licensing layer unproven |
| **Walden Robotics** | 🇺🇸 | Factory tasks change; robots are too rigid | ✅ Strongest *evidence* (in production), ⚠️ captive-customer test |
| **Rhoda AI** | 🇺🇸 | Real-robot training data is too scarce/expensive | ✅ Most falsifiable, cleanest thesis |

**Pattern:** The durable problem underneath all three is the same — a
**general-purpose policy that acts reliably in the messy physical world**, and the
**data** to train it. That problem is *true*. The divergence is in the *business
bet*: sell a **horizontal brain** (PsiBot), own a **vertical full stack**
(Walden), or crack the **data bottleneck with video** (Rhoda).

Two tells worth remembering this cycle:
1. **When a customer leads the round** (Chery→PsiBot, Toyota→Walden), read
   "validated demand" cautiously — strategic capital and product-market fit look
   identical on a term sheet.
2. **"General-purpose" is doing a lot of work.** The honest version of every pitch
   here is narrow today; the *true* problem is whether it generalizes tomorrow.

---

### Sources
- [Bloomberg — China's Psibot hits $1.48B valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [TNW — Psibot bets on 'world models' at $1.48B](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [TechTimes — Chery bets on PsiBot's VLA platform](https://www.techtimes.com/articles/321342/20260723/chery-bets-psibots-vla-platform-china-births-another-embodied-ai-unicorn.htm)
- [Value Add VC — PsiBot, China's 22nd embodied-AI unicorn](https://valueaddvc.com/blog/psibot-1-48b-valuation-china-embodied-ai-unicorn-chery-2026)
- [Bloomberg — Toyota-backed Walden launches at $1.1B](https://www.bloomberg.com/news/articles/2026-07-15/toyota-backed-robotics-startup-walden-launches-with-1-1-billion-valuation)
- [The Robot Report — Walden launches at $1.1B for general-purpose robots](https://www.therobotreport.com/walden-robotics-launches-1-1b-valuation-general-purpose-robots/)
- [Business Wire — Walden Robotics launches with $300M](https://www.businesswire.com/news/home/20260715089377/en/Walden-Robotics-Launches-with-$300-Million-to-Put-General-Purpose-Robots-to-Work-Today)
- [The Robot Report — Rhoda AI exits stealth with $450M, trains robots from video](https://www.therobotreport.com/rhoda-ai-exits-stealth-with-450m-to-train-robots-from-video/)
- [TechFundingNews — Khosla-backed Rhoda raises $450M at $1.7B](https://techfundingnews.com/rhoda-ai-450m-series-a-stealth-exit-robotics/)
- [SCMP — China AI startup funding triples to $16B in Q1](https://www.scmp.com/tech/tech-trends/article/3354502/chinas-ai-start-funding-triples-us16b-first-quarter-amid-bets-llms-robotics)
