# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-24*

The single freshest AI startup story on the wire today is **PsiBot** (China),
which hit a **$1.48B valuation** in a round disclosed **July 23, 2026** — barely
24 hours ago. This edition leads with it, pairs it with the two newest US launches
(both this same week), and then does the harder thing: asks whether the problem
each claims to solve is the **true, durable** one, or a narrative sized for the
funding cycle.

---

## 🇨🇳 China — the day's headline

### PsiBot — betting the company on "world models"

**What's new:** PsiBot is raising ~$100M at a **$1.48B valuation** (disclosed
**July 23, 2026**), led by carmaker **Chery Automobile** with sensor maker **Lens
Technology** (an Apple/Tesla supplier) participating. That takes total raised to
~$300M since the company was founded in **2024**. It was built by three people: a
**Peking University dean**, an **Alibaba/Tencent robotics veteran**, and a
**Stanford scholar**.

**Stated problem:** Language models answer questions; they don't *act* in the
physical world. PsiBot builds **world models** — AI that lets robots and
self-driving systems **perceive physics and predict the consequences of actions**,
so a machine can manipulate objects and move through space rather than just chat.
It gathers its *own* training data with **bespoke sensor gloves and humanoid
robots**, and is piloting inside a large Chinese logistics firm and a major
fibre-optic cable maker.

**Deep dive — is it the true problem?**
- **The real part:** This *is* a genuine frontier. The gap between "LLM that can
  describe folding a box" and "robot that reliably folds the box on a noisy factory
  line" is the central unsolved problem in embodied AI. Real pilots at real
  industrial customers, plus a strategic carmaker on the cap table, mean this isn't
  pure vaporware — Chery wants this for factories and vehicles, not slideware.
- **The catch — data, not the thesis:** The thesis (robots need a predictive model
  of the physical world) is widely shared — Yann LeCun, Physical Intelligence, and
  Rhoda AI are all chasing it. So PsiBot's *stated* problem is real but **not
  differentiated**. The true, load-bearing problem it's actually taking on is
  quieter: **where does the training data come from?** PsiBot's answer — bespoke
  gloves and its own humanoids collecting bespoke demonstrations — is expensive and
  slow to scale, the opposite of the "internet-scale video" bet its US rival Rhoda
  is making. Whether hand-collected robot data generalizes beyond the exact tasks
  demoed is the unproven crux.
- **The label risk:** "World model" is doing a lot of marketing work across this
  whole category in 2026. It describes an aspiration more than a settled technical
  artifact. When several unicorns share one buzzword and diverge on *method*, the
  valuation is partly a bet on the word.
- **Verdict:** The underlying problem (embodied AI needs physical prediction) is
  **true and durable**. But it's a crowded truth. PsiBot's real, differentiated
  bet is the **data-collection strategy** — and that's the part carrying the most
  risk, not the part in the headline.

---

## 🇺🇸 United States — the newest launches this week

### 1. Glow — endpoint security "for the AI era" (exited stealth **Jul 22**)

**What's new:** Palo Alto-based **Glow** emerged from stealth **July 22, 2026**
with a **$180M Series A at a $1.2B valuation** (Sequoia, Cyberstarts, Greenoaks,
Redpoint, Index, Lux…), founded by ex-Meta/Snowflake execs.

**Stated problem:** AI is reshaping how enterprises secure employee devices;
legacy endpoint tools weren't built for an environment where AI agents run on and
act through those devices.

**Deep dive:** The real problem here is **narrower than the pitch**. "Endpoints are
under-secured" is a decades-old, genuine pain — but "*AI era*" is the framing that
justifies a $1.2B day-one valuation. The true question is whether agent-driven
endpoints are a **new attack surface needing a new product**, or a feature the
incumbents (CrowdStrike, SentinelOne) bolt on. Real problem; **the "AI era" wrapper
is the valuation lever**, and that's the part to scrutinize.

### 2. Gritt — robots that build solar plants (exited stealth **Jul 21**)

**What's new:** **Gritt** exited stealth **July 21, 2026** with a **$26M Series A**
(Obvious Ventures, USV; ~$32M total), from two Carnegie Mellon roboticists.

**Stated problem:** Building utility-scale solar farms is repetitive, labor-scarce,
outdoor manual work — a clean, bounded task robots can automate ("then, everything
else").

**Deep dive:** This is the **most honest problem** of the three. It's narrow,
physical, measurable (panels installed per day), and the labor shortage is real.
The "then everything else" is the usual robotics moonshot tax, but the *wedge* — a
dull, structured, high-volume job — is exactly where embodied AI actually works
today. Least hype-to-substance ratio in this edition.

---

## Bottom line: which "problems" are the true ones?

| Startup | Country | Disclosed | Stated problem | Is it the *true* problem? |
|---|---|---|---|---|
| **PsiBot** | 🇨🇳 | Jul 23 | Robots need physical-world prediction (world models) | ✅ True & durable, ⚠️ but crowded — real bet is on hand-collected **data scaling** |
| **Glow** | 🇺🇸 | Jul 22 | Endpoint security for the AI era | ✅ Real pain, ⚠️ "AI era" wrapper is the valuation lever |
| **Gritt** | 🇺🇸 | Jul 21 | Automate solar-plant construction | ✅ Narrow, physical, honest — best hype-to-substance ratio |

**Pattern of the week — embodied AI is the theme.** Three of the freshest
launches are about getting AI to *act in the physical world* (PsiBot, Gritt) or
to defend the physical devices AI now runs on (Glow). The most quotable number —
PsiBot's $1.48B — rests on the **least proven mechanism** (does bespoke,
hand-collected robot data generalize?). The soberest bet — Gritt — leads with the
task, not the valuation. The old tell holds: **when a launch leads with its
valuation or a buzzword instead of its mechanism, that gap is usually where the
real risk lives.**

---

### Sources
- [Bloomberg — China's Psibot hits $1.48B valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [The Next Web — Psibot bets $1.48B on 'world models'](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [Sahm Capital — PsiBot's $280M and China's embodied-AI bet](https://www.sahmcapital.com/news/content/psibots-280m-fundraising-signals-chinas-bet-on-embodied-ai-2026-03-17)
- [TechCrunch — Glow emerges from stealth at $1.2B](https://techcrunch.com/2026/07/22/glow-emerges-from-stealth-at-1-2b-valuation-to-challenge-endpoint-security-in-the-ai-era/)
- [TechCrunch — Gritt exits stealth to build solar plants with robots](https://techcrunch.com/2026/07/21/gritt-exits-stealth-with-34-million-for-robots-to-build-solar-plants-then-everything-else/)
- [TechFundingNews — Rhoda AI's $450M video-trained robotics bet (for contrast)](https://techfundingnews.com/rhoda-ai-450m-series-a-stealth-exit-robotics/)
- [Tech Startups — VC funding roundup, July 23, 2026](https://techstartups.com/2026/07/23/venture-capital-startup-funding-roundup-july-23-2026-accel-andreessen-horowitz-battery-ventures-iconiq-jane-street-sequoia-more/)
</content>
</invoke>
