# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-26*

This edition tracks the *freshest* AI startups making news in the US and China as
of late July 2026, summarizes the problem each claims to solve, and then presses
on the harder question: **is that the *true* problem — a real, durable one — or a
narrative tuned to the funding cycle?**

**Headline of the fortnight:** the money has moved. July 2026's biggest launches
are almost all **physical / embodied AI** (robots, world models) rather than pure
LLMs. That rotation is itself the story worth interrogating below.

---

## 🇨🇳 China — the *single newest* on this list

### 1. Psibot (Lingchu Intelligence) — embodied AI "world model" platform

**What's new:** On **July 23, 2026**, Bloomberg reported Psibot is closing a
**~$100M round at a $1.48B valuation**, led by carmaker **Chery Automobile** with
sensor/glass supplier **Lens Technology** (an Apple/Tesla vendor) participating.
Founded in 2024, it has now raised ~$300M total. Bloomberg notes it is *at least
the 22nd Chinese embodied-AI company to cross unicorn status in 2026 alone.*
Founders: a Peking University dean, an Alibaba/Tencent robotics veteran, and a
Stanford scholar who studied under Fei-Fei Li.

**Stated problem:** Robots can't generalize. Psibot's pitch is **not** to be a
robot maker but an **intelligence layer** — a Vision-Language-Action (VLA)
"world model" that predicts how the physical world moves and can be **licensed to
any robot maker**. Solve the brain once; sell it to every body.

**Deep dive — is it the true problem?**
- **Real part:** Generalization *is* the true bottleneck in robotics. Hardware is
  increasingly commoditized; the durable, defensible layer is the model that
  transfers across tasks and embodiments. A licensable "brain" is a genuinely
  better business than yet another humanoid.
- **The catch — three of them:**
  1. **Crowding.** Being the "22nd unicorn" in one country in one year is the
     tell. When two dozen firms claim the *same* platform thesis, the true
     problem isn't the model — it's **why yours wins**, and that's unproven.
  2. **The platform paradox.** A neutral, license-to-everyone brain conflicts
     with strategic backers (Chery, Lens) who want an *edge*, not a utility every
     rival can buy. Platform ambitions and captive-supply-chain capital pull in
     opposite directions.
  3. **Evidence gap.** "World model" is doing heavy lifting. There's little public
     evidence of cross-embodiment transfer at deployment scale — the exact claim
     the valuation rests on.
- **Verdict:** The stated problem (**robot generalization via a licensable world
  model**) is **the true one** — arguably the most important problem in embodied
  AI. But at $1.48B it's priced on the *thesis*, not on demonstrated transfer, in
  the most overcrowded category in China. **Right problem; unproven that this is
  the right winner.**

### 2. Context: the embodied-AI gold rush

Psibot isn't an outlier — it's the 22nd unicorn of a pattern. China is
industrial-policy-routing capital into embodied AI the way it did EVs. The
*aggregate* bet (China owns the robot-brain layer) may be right even if most
individual companies here are not — a classic "the sector wins, the names don't"
setup for investors.

---

## 🇺🇸 United States — the latest big launch

### 1. Walden Robotics — general-purpose robots doing real work *today*

**What's new:** Launched from stealth on **July 15, 2026** with **$300M at a
$1.1B valuation**, co-led by **Toyota** (Motor Corp + Invention Partners +
Ventures) and Deviation Capital, with **NVIDIA, Boeing, Samsung, CoreWeave,
Menlo** and others. Spun out of Toyota Research Institute in Jan 2026; its robots
have reportedly been doing production work at a **Toyota plant in North America
since February**.

**Stated problem:** Robots demo well but don't *do useful work* in messy real
environments. Walden's answer: **Large Behavior Models (LBMs)** that let robots
learn new tasks fast and **improve through real-world practice**, deployed
side-by-side with people in manufacturing/logistics from day one.

**Deep dive — is it the true problem?**
- **Real part:** "Deployed and earning today, learning in the loop" is the
  strongest possible antidote to robotics' chronic **demo-to-deployment gap**.
  Revenue-generating work in a *real Toyota plant* is evidence, not a video.
- **The catch:** "General-purpose" is the industry's favorite overclaim. Running
  in one automaker's tightly-controlled line (with that automaker as lead
  investor) is a **long way from general**. The true test is transfer to
  customers who *aren't* your co-investor and environments Toyota didn't design.
- **Verdict:** The stated problem (**close the demo→deployment gap with robots
  that learn on the job**) is **true and well-chosen** — and Walden has more
  deployment evidence than most. The open question is whether "general-purpose"
  survives contact with a second, un-cozy customer. **Real problem; strongest
  evidence base on this list; generality still to be proven.**

### 2. Radical Numerics — "general biological intelligence" (the non-robot bet)

**What's new:** Launched **June 15, 2026** with a **$50M seed** (Emergence
Capital; Patrick Collison among pre-seed backers). Founders are the Evo / Evo 2
team (Stanford + Liquid AI alumni) who pioneered generative genomics.

**Stated problem:** Biology has no foundation model that reasons *across* DNA,
RNA, and proteins at once. Radical is building one integrated multimodal model
for drug targets, cancer diagnostics, and biosecurity.

**Deep dive:** The problem is **true and unusually deep** — a real cross-modal
gap, not a repackaged app. The risk isn't the thesis; it's **validation latency**:
biology's ground truth arrives on wet-lab and clinical timescales, so the moat is
real but proof is *years* out, not quarters. A rare case where the true problem is
clearly identified and the honest caveat is simply *time*.

---

## Bottom line: which "problems" are the true ones?

| Startup | Country | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **Psibot** | 🇨🇳 | Licensable "world model" for robot generalization | ✅ Right problem, ⚠️ 22nd unicorn — unproven it's the winner |
| **Walden Robotics** | 🇺🇸 | Close the demo→deployment gap; robots that learn on the job | ✅ True + best deployment evidence, ⚠️ "general" unproven beyond Toyota |
| **Radical Numerics** | 🇺🇸 | One foundation model across DNA/RNA/proteins | ✅ Deep & true, ⚠️ validation is years out |

**Pattern to notice:** July 2026's newest capital rotated hard from *language* to
*physical* AI. The genuinely true problem underneath all three is the same one —
**generalization in the messy real world**, whether the "world" is a factory
floor (Walden), any robot body (Psibot), or a cell (Radical). The reliable tell
this cycle: **who has robots or models doing real work outside their own lab.**
Walden shows the most; Psibot is priced as if it already has, before the public
evidence does. When a launch leads with its unicorn count instead of its
deployment data, that's still the tell.

---

### Sources
- [Bloomberg — China's Psibot hits $1.48B valuation (Jul 23, 2026)](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [TechTimes — Chery bets on Psibot's VLA platform](https://www.techtimes.com/articles/321342/20260723/chery-bets-psibots-vla-platform-china-births-another-embodied-ai-unicorn.htm)
- [The Next Web — Psibot bets on 'world models'](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [Business Wire — Walden Robotics launches with $300M (Jul 15, 2026)](https://www.businesswire.com/news/home/20260715089377/en/Walden-Robotics-Launches-with-$300-Million-to-Put-General-Purpose-Robots-to-Work-Today)
- [The Robot Report — Walden Robotics launches at $1.1B valuation](https://www.therobotreport.com/walden-robotics-launches-1-1b-valuation-general-purpose-robots/)
- [Tech Startups — Walden deploys robots at Toyota factory](https://techstartups.com/2026/07/15/walden-robotics-emerges-from-stealth-with-300m-in-funding-at-1-1b-valuation-deploys-general-purpose-ai-robots-at-toyota-factory/)
- [Fortune — Radical Numerics raises $50M to reinvent biology](https://fortune.com/2026/06/15/exclusive-ai-dna-radical-numerics-eric-nguyen-biology-biodefense-drug-discovery/)
- [SiliconANGLE — Radical Numerics launches with $50M](https://siliconangle.com/2026/06/15/radical-numerics-launches-50m-build-general-biological-intelligence/)
- [Crescendo AI — Latest AI startup funding news 2026](https://www.crescendo.ai/news/latest-vc-investment-deals-in-ai-startups)
