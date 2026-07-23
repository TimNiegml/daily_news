# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-23*

This edition tracks the freshest AI startup news breaking today across the US and
China, summarizes the problem each claims to solve, and then does the harder deep
dive: **is that the *true* problem — the real, durable one — or a narrative
tuned for the funding cycle?**

The through-line this week is that the money has visibly rotated from *LLMs* to
**embodied AI / robotics** — machines that act in the physical world. The two
headline stories below are both robots, and that is the story.

---

## 🇨🇳 China

### 1. PsiBot (Lingchu Intelligence) — today's headline, now a $1.48B unicorn

**What's new (2026-07-23):** PsiBot is closing a new round of **~$100M at a
$1.48B valuation**, led by carmaker **Chery Automobile** with sensor-maker **Lens
Technology** (an Apple/Tesla supplier) participating. Founded only in **2024**,
it has now raised **~$300M** in about a year — a $280M/¥2B round landed back in
March, and this new raise roughly doubles the paper valuation four months later.

**Stated problem:** Embodied AI has been stuck at the demo stage. PsiBot pairs
fast-improving "VLA" (vision-language-action) models with dexterous-manipulation
hardware to move robots **out of flashy demos and into real deployments** —
logistics, and a large-scale real-world data-collection pipeline. Its Psi R1
robot is pitched on *long-horizon* autonomy (its mahjong demo runs 30+ minutes of
continuous reasoning in an open environment) rather than a canned party trick.

**Deep dive — is it the true problem?**
- **Real part:** The genuine bottleneck in embodied AI *is* data and reliable
  long-horizon manipulation, not another slick highlight reel. PsiBot's framing —
  the "nuts-and-bolts" of dexterity and a data-collection flywheel — targets the
  actual wall, and having **Chery** (a factory/logistics buyer) and **Lens** (a
  hardware/sensor supplier) on the cap table means the money arrives attached to
  real deployment surface, not just belief.
- **The catch:** The valuation is running well ahead of the evidence. A **2x
  markup in four months** for a two-year-old company, absent disclosed revenue or
  deployment scale, is a *capital-availability* signal (China's state-backed
  robotics push) as much as a *traction* signal. Chinese embodied-AI valuations
  are inflating industry-wide — Kunlunxing raised "several billion yuan" within
  three months of incorporation — so PsiBot is riding a sector tide, not standing
  alone on it.
- **Verdict:** The problem (embodied AI must cross from demo to deployment) is
  **true and durable**. Whether *PsiBot specifically* has solved it, or is simply
  the best-funded expression of a national bet, is unproven. **Watch for revenue
  and deployment counts, not valuation.**

### 2. Sector context — the money moved to robots and to DeepSeek

- **DeepSeek** reportedly raised **$7.4B at a ~$50B valuation** (Tencent + CATL +
  the national AI fund) — the single largest event of the cycle, and still the
  most defensible thesis in Chinese AI: **efficiency** (competitive models at a
  fraction of the compute cost). Brute-force scaling being economically
  unsustainable is a *true* problem; the risk is that efficiency techniques get
  copied.
- **AIsphere** closed **$439M Series C** (led by Alibaba) in AI video on July 14.
- Chinese AI startups pulled in **>¥110B ($16.2B) in Q1 2026**, and AI took
  **>60% of all Asian VC in Q2** (~$26B) — the highest on record, now backed by a
  new **¥1T ($144B) national guidance fund**.

---

## 🇺🇸 United States

### 1. Rhoda AI — the US mirror image of PsiBot (video-trained robots)

**What's new:** Rhoda AI exited 18 months of stealth with a **$450M Series A at a
$1.7B valuation** — backers include **Khosla Ventures, Temasek, Premji Invest,
Mayfield, Capricorn, and John Doerr**. It unveiled **FutureVision**, a "Direct
Video Action" (DVA) model.

**Stated problem:** Same wall as PsiBot — getting **robots out of the lab and into
the real world** — but the bet on *how* is different. Instead of collecting
robot-teleoperation data, Rhoda learns physical dynamics by watching a **vast
corpus of internet video**, continuously forecasts what happens next, and converts
those predictions into actions many times per second.

**Deep dive — is it the true problem?**
- **Real part:** The single biggest cost in robotics is **teleoperated training
  data**. If internet video can substitute, the economics of the whole field
  change. That is precisely the *true* problem — and it's the same one PsiBot is
  attacking from the hardware/data-flywheel side. Two of the best-funded robotics
  launches of 2026, one in each country, independently converging on "data is the
  bottleneck" is strong evidence the problem is real.
- **The catch:** Internet video lacks **actions and forces** — you see a hand
  close on a cup, not the grip force or the failed attempts. Bridging that
  "perception-to-control" gap purely from passive video is the exact thing that
  has repeatedly under-delivered; a $1.7B pre-deployment valuation prices in that
  it works at scale, which is not yet shown.
- **Verdict:** The problem (robot data is too expensive) is **true**. Whether
  passive video alone closes the action gap is the **high-variance bet** — the US
  data-light thesis vs. China's data-heavy hardware thesis, same problem, opposite
  wagers.

### 2. Radical Numerics — "general biological intelligence"

**What's new:** Launched with a **$50M seed** (Emergence Capital), founded by
ex-**Liquid AI** researchers. Building multimodal models that learn directly
across **DNA, RNA, and proteins** as one system; previewing *Omnii*, a genome
language model for human health and biodefense.

**Deep dive:** The stated problem — biology is studied in **siloed modalities**
when it's actually one coupled system — is a *true* structural problem, and a
credible team. The open question is the perennial one for bio-AI: whether the
models produce **experimentally validated** wins (drug targets, diagnostics) or
impressive in-silico predictions that don't survive the wet lab. Real problem,
verdict pending on validation.

---

## Bottom line: which "problems" are the true ones?

| Startup | Country | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **PsiBot** | 🇨🇳 | Embodied AI must cross demo → deployment | ✅ True & durable; ⚠️ valuation ahead of evidence |
| **Rhoda AI** | 🇺🇸 | Robot training data is too expensive | ✅ True; ⚠️ passive-video bet is high-variance |
| **DeepSeek** | 🇨🇳 | Brute-force scaling is unsustainable | ✅ Strongest, most defensible thesis |
| **Radical Numerics** | 🇺🇸 | Biology is studied in silos | ✅ Real; ❓ pending wet-lab validation |

**Pattern:** The most durable problem this week is shared, not owned — **robot
data / embodied deployment** — and the two headline startups are the *same bet
split across the Pacific*: China (PsiBot) throws hardware, factory partners, and a
data flywheel at it; the US (Rhoda) throws internet video and a prediction model
at it. When the freshest, best-funded launches in both countries independently
converge on one bottleneck, that's the tell that the *problem* is real. The tell
that a *valuation* is ahead of itself is the same as always: a 2x markup in four
months, or a $1.7B tag before a single disclosed deployment.

---

### Sources
- [Bloomberg — China's Psibot Hits $1.48B Valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [Gasgoo — PsiBot completes ¥2B financing](https://autonews.gasgoo.com/articles/icv/seeds-psibot-announces-completion-of-2-billion-yuan-financing-2031589417448222721)
- [Sahm Capital — PsiBot's $280M signals China's embodied-AI bet](https://www.sahmcapital.com/news/content/psibots-280m-fundraising-signals-chinas-bet-on-embodied-ai-2026-03-17)
- [PsiBot — Psi R1 / VLA long-horizon tasks](https://www.psibot.ai/en/007_en/)
- [The Robot Report — Rhoda AI exits stealth with $450M](https://www.therobotreport.com/rhoda-ai-exits-stealth-with-450m-to-train-robots-from-video/)
- [TechFundingNews — Khosla-backed Rhoda raises $450M at $1.7B](https://techfundingnews.com/rhoda-ai-450m-series-a-stealth-exit-robotics/)
- [SiliconANGLE — Radical Numerics launches with $50M](https://siliconangle.com/2026/06/15/radical-numerics-launches-50m-build-general-biological-intelligence/)
- [Caixin — Kunlunxing raises multibillion yuan within 3 months](https://www.caixinglobal.com/2026-06-24/embodied-ai-startup-kunlunxing-lands-multibillion-yuan-raise-within-three-months-of-launch-102456843.html)
- [Crunchbase News — China & AI lead Asia's Q2 funding peak](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
- [Memeburn — DeepSeek's $7B funding push](https://memeburn.com/deepseeks-7-billion-ai-funding-push-shakes-2026-race/)
