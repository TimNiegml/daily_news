# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-16*

The mid-July batch is unusually concrete: two US startups came out of stealth on
**July 15** with *deployed, revenue-relevant* products, and China's DeepSeek is
already raising again barely a month after its first outside round. As always,
this edition summarizes the problem each claims to solve and then presses on the
harder question: **is that the *true* problem — the durable, load-bearing one —
or a narrative shaped for the funding cycle?**

---

## 🇺🇸 United States

### 1. Walden Robotics — general-purpose robots that already do factory work

**What's new:** Cambridge, MA-based **Walden Robotics** emerged from stealth on
**July 15, 2026** with a **~$300M seed** at a **$1.1B valuation**, co-led by
**Deviation Capital and Toyota** (plus Nvidia, Boeing, Samsung Ventures,
CoreWeave Ventures). It was spun out of the Toyota Research Institute in January
by **Russ Tedrake** (MIT professor; ran TRI's Large Behavior Models group).
Crucially, its robots have been **doing real production work at a Toyota plant in
North America since February** — pilot to paid work in under two months.

**Stated problem:** Robots are stuck in the lab. Walden builds its own hardware,
software, and AI models ("Large Behavior Models") so a *general-purpose* robot
can learn on the job and be useful in industry **today**, not after years of
per-task engineering.

**Deep dive — is it the true problem?**
- **Real part:** The bottleneck in robotics has never been demos — it's
  *generalization and reliability in a messy real environment*. Walden leads with
  the one thing that actually settles that argument: a robot **already in
  production at a paying customer**. That is the strongest possible evidence a
  robotics launch can offer, and it's rare.
- **The catch:** The customer, lead investor, and lab-of-origin are **all
  Toyota**. A single strategic anchor can flatter both the deployment story and
  the $1.1B mark. The true test is the *second* customer — a factory Toyota
  doesn't own — and whether the Large Behavior Model transfers across tasks and
  embodiments without a Walden expert team hand-holding each site.
- **Verdict:** The problem (robots don't generalize into real work) is **true and
  important**. The evidence is unusually strong but **concentrated in one
  patron**. Grade it *real problem, traction-not-yet-independent*.

### 2. Oak — an identity control plane for the age of AI agents

**What's new:** **Oak** (founders Shai Morag & Tal Marom) exited stealth on
**July 15** with **$60M seed** (co-led by Accel, Greylock, CRV). It's building an
"AI-native **Identity Operating System**" — a single control plane that governs
*every* identity in an org: human, machine, and **AI agent**. It says the product
is **already GA and deployed** across enterprise customers.

**Stated problem:** Legacy identity governance is a fragmented pile of tools that
"were never built to work as one." Autonomous AI agents now spin up
**non-human identities** faster than anyone can govern them, and the old stack
can't keep up.

**Deep dive — is it the true problem?**
- **Real part:** The explosion of **non-human / agent identities** is a genuine,
  measurable security gap — machine identities already outnumber human ones by a
  wide margin, and agentic automation accelerates it. Governing them is a real,
  unglamorous, recurring pain.
- **The catch:** Identity is one of the **most crowded** categories in security
  (Okta, Microsoft, CyberArk, plus a wave of agentic-IAM startups). "Rip out your
  fragmented stack and adopt one new platform" is exactly the promise every prior
  entrant made; the moat is execution, not insight. "Already GA" is the claim to
  verify — breadth and depth of real deployments, not logos.
- **Verdict:** The problem (agents break the identity model) is **true**. Whether
  a *new* platform beats incumbents bolting agent-identity onto what enterprises
  already own is the open, competitive question. *Real problem, contested moat.*

### 3. Also on the July 15 tape
- **TYLsemi** (San Jose): oversubscribed **$43M** early-stage round for **custom
  AI-inference silicon** — the same "GPUs are too general" thesis as Etched, one
  tier down the stack.

---

## 🇨🇳 China

### 1. DeepSeek — raising again, one month later, ahead of an IPO

**What's new:** DeepSeek closed its **first-ever external round (~$7B, ~$52B
post-money)** in June — and by **July 14–15** was already reported to be opening a
**new round at a ~$71B pre-money (~$74B) valuation**, while beginning **IPO prep**
in mainland China (potential filing this year, debut ~2027).

**Stated problem (implicit in the capital plan):** Fund **gigawatt-scale
proprietary data centers, in-house inference chips, and agent products** — i.e.,
turn efficiency leadership into an owned, vertically-integrated stack.

**Deep dive — is it the true problem?** DeepSeek's durable thesis remains
**efficiency** (frontier-level models at a fraction of the cost), which is the
most defensible problem in Chinese AI. But this fundraising *pivots the story*:
from "we do more with less" to "we need enormous capital for our own compute and
silicon." That's a **real** need under export controls — but it also **dilutes
the very efficiency narrative** that made DeepSeek distinctive. A 37% valuation
step-up in ~one month is a **market-appetite** signal as much as a fundamentals
one. *Real underlying problem; watch that the capital-intensity story doesn't
quietly replace the efficiency one.*

### 2. Even Realities — camera-less AI smart glasses

**What's new:** Shenzhen's **Even Realities** (ex-Apple founder Will Wang) hit a
**$1B valuation** on a **$150M pre-Series B** (**July 6**) led by **Meituan and
Tencent**. Its **G2** glasses deliberately ship **without a camera**, doing
notifications, navigation, and live translation via a lens heads-up display.

**Deep dive — is it the true problem?** The stated problem is **privacy** — put
AI on your face **without filming everyone around you**, the opposite of Meta's
camera-first Ray-Bans. That's a *genuine* social objection to the category's
leader, and a real product wedge (the market grew 167% YoY). The risk: "no
camera" is a **differentiator, not a moat** — trivial for Meta to offer a
camera-less SKU — and it removes the sensor that unlocks the most compelling
agentic use cases. *Real friction, narrow and copyable wedge.*

---

## Bottom line: which "problems" are the true ones?

| Startup | Stated problem | Is it the *true* problem? |
|---|---|---|
| **Walden Robotics** 🇺🇸 | Robots don't generalize into real work | ✅ True & important; ⚠️ traction concentrated in one patron (Toyota) |
| **Oak** 🇺🇸 | AI agents break the identity model | ✅ Real, unglamorous gap; ⚠️ crowded category, moat = execution |
| **TYLsemi** 🇺🇸 | GPUs waste silicon on inference | ✅ Real (Etched's thesis, smaller) |
| **DeepSeek** 🇨🇳 | Owned compute/chips for efficient AI | ✅ Strong thesis; ⚠️ capital-intensity story eroding the efficiency one |
| **Even Realities** 🇨🇳 | AI wearables without surveillance | ⚠️ Real friction, but copyable wedge |

**Pattern this week — evidence is getting more concrete.** The strongest new
entrant (**Walden**) leads with a *deployed, paying* use case instead of a
valuation, and even the security play (**Oak**) claims GA rather than a roadmap.
The two things to discount are the same as ever: **single-patron traction**
(Walden's all-Toyota stack) and **valuation velocity outrunning fundamentals**
(DeepSeek's 37% step-up in a month). When a launch leads with a customer doing
real work, believe more; when it leads with the valuation, believe less.

---

### Sources
- [TechCrunch — Oak steps out of stealth with $60M to fix the AI-agent identity mess](https://techcrunch.com/2026/07/15/backed-by-60m-in-funding-oak-steps-out-of-stealth-to-fix-the-identity-mess-that-ai-agents-are-making-worse/)
- [PR Newswire — Oak raises $60M to build the AI-Native Identity Operating System](https://www.prnewswire.com/news-releases/oak-raises-60m-in-seed-funding-to-build-the-ai-native-identity-operating-system-302826349.html)
- [Bloomberg — Toyota-backed Walden Robotics launches at $1.1B valuation](https://www.bloomberg.com/news/articles/2026-07-15/toyota-backed-robotics-startup-walden-launches-with-1-1-billion-valuation)
- [Business Wire — Walden Robotics launches with $300M](https://www.businesswire.com/news/home/20260715089377/en/Walden-Robotics-Launches-with-$300-Million-to-Put-General-Purpose-Robots-to-Work-Today)
- [The Robot Report — Walden Robotics launches at $1.1B for general-purpose robots](https://www.therobotreport.com/walden-robotics-launches-1-1b-valuation-general-purpose-robots/)
- [Tech Startups — VC & startup funding roundup, July 15, 2026](https://techstartups.com/2026/07/15/venture-capital-startup-funding-roundup-july-15-2026-accel-crv-greylock-goldman-sachs-khosla-ventures-m13-and-nava-ventures/)
- [Bloomberg — DeepSeek readies IPO filing, weighs new funding round](https://www.bloomberg.com/news/articles/2026-07-14/deepseek-mulls-new-funding-weeks-after-7-billion-round-ft-says)
- [Tech Startups — DeepSeek eyes $74B valuation ahead of planned IPO](https://techstartups.com/2026/07/15/deepseek-eyes-74-billion-valuation-in-new-funding-round-ahead-of-planned-ipo/)
- [TechCrunch — Even Realities hits $1B valuation with $150M led by Meituan, Tencent](https://techcrunch.com/2026/07/06/smart-glasses-maker-even-realities-hits-1b-valuation-with-150m-funding-led-by-meituan-tencent/)
- [CNBC — Apple veteran takes on Meta with $1B smart-glasses maker](https://www.cnbc.com/2026/07/06/apple-veteran-takes-on-meta-with-1-billion-smart-glasses-maker.html)
