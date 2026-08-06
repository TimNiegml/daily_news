# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-08-06 · Previous edition: [2026-07-10](./2026-07-10-latest-ai-startups.md)*

This edition covers the newest AI startups and funding events in the US and
China since the last brief (mid-July → first week of August 2026). For each one:
what problem it *says* it solves, and then the harder question — **is that the
true problem?** A true problem is one that would still be there if the funding
cycle stopped: structural, verifiable, and not dissolvable by an incumbent
shipping a feature.

This month also delivered something rare: **evidence that overturns a verdict
from the last edition.** See the DeepSeek entry.

---

## 🇺🇸 United States

### 1. Oak — an "Identity Operating System" for humans, machines, and agents

**What's new:** Emerged from stealth **July 15, 2026** with a **$60M seed**
co-led by **Accel, Greylock, and CRV** (plus Hetz Ventures, AlphaDrive).
Founded by **Shai Morag** (serial security founder) and **Tal Marom**. Notably,
the product is already **GA and deployed** at enterprise customers — unusual for
a seed announcement.

**Stated problem:** The legacy identity stack (fragmented IGA + identity
security tools) can't govern the exploding population of **non-human identities
and AI agents**. Oak replaces it with one continuously-updated control plane: an
AI connector framework reaches any app — on-prem, cloud, SaaS, or homegrown —
and builds a **live identity graph** from raw evidence.

**Deep dive — is it the true problem?**
- **The stated framing is the weaker half.** "AI agents need identity governance"
  is a forward-looking narrative — the agent population is real but early, and
  narratives priced on future volume are exactly what this cycle overpays for.
- **The real problem is older and more boring:** most enterprises have *never*
  had an accurate inventory of who and what can access what. Service accounts,
  stale credentials, and orphaned machine identities predate LLMs by twenty
  years. Agents don't create that mess; they make an existing, unfixed mess
  acute and fast-moving.
- **That reframing is good news for Oak,** because a problem that already hurts
  today is verifiable in a way that a projected one isn't — and the GA-at-seed
  status suggests customers confirmed it. But it also names the real competitor:
  **incumbent IGA vendors (SailPoint, Okta, Microsoft Entra)**, not a greenfield.
  The bet is that "rebuild the control plane from evidence" beats "bolt agents
  onto an existing IGA product." That's an execution race, not a moat.
- **Verdict:** ✅ True problem — but the durable one is *identity inventory
  debt*, not *agents*. Watch whether their wedge is sold on today's pain or
  tomorrow's story.

### 2. AegisAI — LLM-built defenses against LLM-built spear phishing

**What's new:** **$36M Series A** led by **Battery Ventures** (Accel and
Foundation Capital following on), announced **July 23** and picked up widely in
early August; total funding **$49M**, less than a year after leaving stealth.
Founders **Cy Khormaee** and **Ryan Luo** spent a decade on security systems at
Google. Customers cited include **Mesh, LangChain, and Lokker**. Funds go to
scaling autonomous defense agents and to GA for **Vanguard**, an agent that
hunts threats beyond the inbox.

**Stated problem:** Attackers now point LLMs at the open internet to research a
specific victim and generate a uniquely personalized message designed to extract
credentials, install malware, or trigger a fraudulent payment.

**Deep dive — is it the true problem?**
- **The real mechanism is a cost-curve inversion, not "AI is scary."** Spear
  phishing was always the most effective attack and always the most expensive —
  it took human research time per target. LLMs collapsed that cost to near zero
  while the defender's cost stayed flat. Asymmetric cost changes are the most
  durable kind of security problem.
- **The sharper structural point:** legacy email security leans on *reputation
  and signatures* — patterns shared across many recipients. Text that is
  **unique per victim** offers no repeated pattern to match. That isn't a
  tuning problem; it's a dead detection paradigm. Genuinely true.
- **The company risk isn't the problem — it's the market.** Email security is
  crowded with well-funded incumbents (Abnormal, Proofpoint) and, more
  dangerously, **Microsoft**, which owns the inbox and can bundle "good enough"
  at zero marginal price. And AegisAI is not alone: **AI security startups have
  taken ~$855M across 150+ seed rounds in 2026, an all-time high.** A true
  problem attracting a hundred companies still means most of them are false.
- **Verdict:** ✅ True problem, ⚠️ contested market. The thesis is right; the
  open question is whether it's a company or a feature.

### 3. Etched — the July thesis, now priced at 2×

**What's new:** Closed a **$300M Series C at a $10.3B valuation** (**July 23,
2026**), led by **Sequoia**, with a16z, SK Hynix, Jane Street, and Diffusion
Capital. That **doubles the ~$5B valuation from December in about seven
months.** Claims ~20× inference speed over Nvidia's H100 and >$1B in signed
contracts. Reports also describe Etched soliciting at $10B and $20B
simultaneously.

**Deep dive:** Last edition's verdict stands — inference cost is a true problem,
and the one-architecture bet is the high-variance part. What changed is *only
the price*. No new public evidence addressed the actual risk (that transformers
mutate faster than fixed-function silicon can follow), yet the valuation
doubled. **Raising at two valuations at once is a market-temperature reading,
not a technical one.** ⚠️ True problem, evidence flat, price up 2×.

---

## 🇨🇳 China

### 1. Fangqing Technology (方擎科技) — the most technically interesting item this month

**What's new:** Shanghai-based AI inference chip startup, **A1 round closed at a
valuation above RMB 10B (~$1.5B)**, reported **August 3–4, 2026**. Led by **Xu
Hui Capital** (the Xuhui district state investment platform) and **Zhuhai
Sci-Tech Industrial Group**, with CICC Capital and Guotai Haitong Creative
Investment participating. Founder **Liang Jun** — former chief architect of
HiSilicon's Kirin SoC and former CTO of Cambricon. **The company has not yet
taped out a chip.**

**Stated problem:** GPUs are the wrong shape for transformer inference. Fangqing
proposes **decoupling** the model into "**Context Aware**" (attention, KV cache)
and "**Context Free**" (feedforward/FFN) components, running each on **separate
hardware units** tuned to its own computational character, with the system
interconnect optimized around the split.

**Deep dive — is it the true problem?**
- **The underlying asymmetry is real and well-documented.** Attention is
  **memory-bandwidth and capacity bound** (the KV cache grows with sequence
  length and batch); FFN is **compute/FLOP bound**. Putting both on one
  homogeneous die guarantees that one of them is starving while the other
  saturates. Software already exploits this — **disaggregated prefill/decode
  serving is standard practice** in modern inference stacks. Fangqing is
  proposing to push a proven software-level insight down into silicon.
- **That makes this a sharper thesis than Etched's.** Etched hardcodes the whole
  transformer graph; Fangqing splits along the one axis where the hardware
  demands genuinely diverge. If transformers evolve, an attention unit and an
  FFN unit are a **less brittle** abstraction than a fully fused pipeline.
- **Where it can fail:**
  1. **Decoupling relocates the bottleneck to the interconnect** — precisely the
     hardest engineering problem in the design. The KV state has to move between
     units, and if that link isn't fast enough the entire premise inverts.
  2. **$1.5B before tapeout is a valuation with zero silicon evidence behind
     it.** Compare Etched, which reached ~$5B *with* a working chip and $1B in
     contracts. The gap between architecture slides and yielded silicon is where
     most AI chip startups die.
  3. **State-led, district-level capital** is investing in strategic
     self-sufficiency as much as in a return — a real tailwind for survival, but
     a weak signal of commercial validation.
  4. **Fab access under export controls** constrains what process node the
     design can actually reach, independent of how good the architecture is.
- **Verdict:** ✅ Strongest *technical* thesis in this brief; ⚠️ weakest
  *evidence-to-valuation* ratio. Watch for tapeout, then for real interconnect
  numbers — not benchmark claims.

### 2. Moonshot AI — the monetization question got an answer

**What's new:** Closed **$3.5B at a $35B valuation** (**July 29, 2026**), far
above its own **$1–2B target**. The **National AI Industry Investment Fund** (a
state vehicle, also a DeepSeek backer) was among the leads. Momentum came from
the **Kimi K3** model. **ARR reportedly rose from ~$100M in March to >$300M by
June 2026.** Moonshot is already seeking *another* round at a **$50B pre-money**
valuation ahead of a planned **Hong Kong IPO**.

**Deep dive:** Last edition flagged the $200M ARR claim as *the* signal to
watch — the difference between "impressive model" and "business." **The evidence
arrived and it favors Moonshot:** roughly 3× ARR growth in a quarter is real
commercial traction, not a land grab. That's a genuine upgrade to the July view.

The new concern is **valuation velocity outrunning evidence velocity**: seeking
$50B pre-money within weeks of closing at $35B re-prices the company ~43% higher
on no new disclosed operating data. Separately, the **open-weight strategy plus
China data-governance exposure** caps how much Western enterprise revenue is
addressable, whatever the model quality. ✅ Real problem, real revenue,
⚠️ price moving faster than proof.

### 3. DeepSeek — the reversal, and the most important datapoint of the month

**What's new:** DeepSeek planned a second round of up to **¥50B at a ¥480–500B
(~$71–74B) pre-money** valuation, ahead of early deliberations on a **STAR
Market IPO** (revenue reportedly nearing **$500M**). Then, around **July 25,
2026**, it **suspended the round** — telling prospective backers agreements
wouldn't be signed — after **unverified transcripts of founder Liang Wenfeng's
private investor meetings went viral** on Chinese social media. In the reported
remarks, Liang said China's AI industry **still trails the US in funding and
compute**, that DeepSeek **remains reliant on Nvidia hardware**, and that it
**cannot yet train its largest models at a scale comparable to leading US labs.**

**Deep dive — this overturns last month's verdict.**
- The July edition called DeepSeek's efficiency thesis "**the strongest, most
  defensible**" in the brief. That needs qualifying. The reported comments — from
  the founder, to investors, in private — describe efficiency as a **mitigation
  for a compute deficit, not a solution to it.** Doing more with less is a real
  and valuable problem to solve. It is *not* the same as making the underlying
  constraint go away, and the market had been reading it as if it were.
- **The reaction is as informative as the content.** A funding round of this size
  collapsing over a founder's *realistic* private assessment says the valuation
  was resting on a narrative of parity that couldn't absorb a candid word from
  the person best positioned to know.
- **Caveat, stated plainly:** the transcripts are **unverified**, DeepSeek has
  not confirmed them, and the company may resume the process later. The *pause*
  is well-reported; the *quotes* are not confirmed.
- **Revised verdict:** ✅ Still a true problem (cost per unit of capability is
  the industry's most durable constraint), but ⬇️ **downgraded from "most
  defensible thesis" to "true problem, oversold as a structural answer."**

---

## Bottom line

| Startup | Country | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **Fangqing** | 🇨🇳 | Attention and FFN need different silicon | ✅ Sharpest technical thesis; ⚠️ $1.5B pre-tapeout |
| **Oak** | 🇺🇸 | Identity governance for AI agents | ✅ Real — but the durable problem is identity *inventory debt*, not agents |
| **AegisAI** | 🇺🇸 | LLM-generated spear phishing defeats signature detection | ✅ True (cost-curve inversion); ⚠️ 150+ seed rivals + Microsoft |
| **Moonshot AI** | 🇨🇳 | Frontier *and monetizable* LLM | ✅ Upgraded — ARR ~3× in a quarter; ⚠️ price outruns proof |
| **Etched** | 🇺🇸 | Inference is too expensive | ✅ True; evidence unchanged since July, price doubled |
| **DeepSeek** | 🇨🇳 | AI scaling is economically unsustainable | ⬇️ Downgraded — efficiency mitigates the compute gap, doesn't close it |

**Three patterns worth carrying forward:**

1. **The strongest signal this month is convergent, not narrative.** Two
   independent, deeply credentialed silicon teams — Etched in the US, Fangqing
   in China, on opposite sides of the export-control wall, with no shared
   incentive — arrived at the same conclusion: *general-purpose GPUs are the
   wrong shape for transformer inference.* When rivals who cannot coordinate
   converge on a problem, that problem is usually real. Convergence is better
   evidence than any single pitch.

2. **Watch valuation velocity against evidence velocity.** Etched doubled in
   seven months on no new public technical evidence. Moonshot is re-pricing ~43%
   higher within weeks. Fangqing is at $1.5B before silicon exists. None of these
   is disqualifying alone; together they describe a market repricing far faster
   than it is learning.

3. **The most valuable news of the month was a candid admission, not a launch.**
   The DeepSeek episode is a reminder that the deep-dive question — *is this the
   true problem?* — is answered less often by announcements than by what happens
   when someone credible says something inconvenient out loud. Note that the
   round paused not because the assessment was wrong, but because it was
   plausible.

*Sourcing note: several items — Fangqing's round, DeepSeek's terms, and the
leaked transcripts — are reported by single or secondary outlets and not
confirmed by the companies. They are flagged as reported throughout.*

---

### Sources
- [TechCrunch — Etched hits $10.3B valuation (Jul 23, 2026)](https://techcrunch.com/2026/07/23/ai-chip-startup-etched-defies-skeptics-hits-10-3b-valuation-from-big-name-investors/)
- [DCD — Etched closes $300M, doubles valuation to $10.3bn](https://www.datacenterdynamics.com/en/news/ai-chip-startup-etched-closes-300m-funding-round-doubles-its-valuation-to-103bn/)
- [PR Newswire — Oak raises $60M for an AI-native Identity Operating System](https://www.prnewswire.com/news-releases/oak-raises-60m-in-seed-funding-to-build-the-ai-native-identity-operating-system-302826349.html)
- [TNW — Oak raises $60M for an AI-native identity platform](https://thenextweb.com/news/oak-60m-seed-ai-native-identity-platform)
- [PR Newswire — AegisAI raises $36M Series A led by Battery Ventures](https://www.prnewswire.com/news-releases/aegisai-raises-36-million-series-a-led-by-battery-ventures-to-fight-the-new-wave-of-ai-spear-phishing-302833624.html)
- [The AI Insider — AegisAI $36M Series A (Aug 3, 2026)](https://theaiinsider.tech/2026/08/03/aegisai-announces-36m-series-a-to-fight-ai-powered-email-attacks-with-ai-agents/)
- [FinTech Global — AegisAI lands $36m to counter AI spear phishing surge](https://fintech.global/2026/07/27/aegisai-lands-36m-to-counter-ai-spear-phishing-surge/)
- [Crunchbase News — AI seed investors flock to cybersecurity (~$855M, 150+ rounds)](https://news.crunchbase.com/cybersecurity/seed-trends-ai-security-startup-funding-2026/)
- [TechNode — Shanghai AI-chip startup completes A1 round above RMB 10B (Aug 4, 2026)](https://technode.com/2026/08/04/shanghai-based-ai-chip-startup-reportedly-completes-a1-round-at-valuation-above-rmb10-billion/)
- [TechTimes — Fangqing hits $1.5B valuation on decoupled inference bet (Aug 3, 2026)](https://www.techtimes.com/articles/322761/20260803/china-ai-chip-firm-fangqing-hits-15b-valuation-decoupled-inference-bet.htm)
- [BigGo Finance — Fangqing breaks $1B valuation, led by former Cambricon CTO Liang Jun](https://finance.biggo.com/news/b070b4ed-7f64-41e9-b631-4a219dc3bfe9)
- [Bloomberg — Moonshot AI passes funding goal to hit $35B value (Jul 29, 2026)](https://www.bloomberg.com/news/articles/2026-07-29/china-s-moonshot-ai-passes-funding-goal-to-hit-35-billion-value)
- [The AI Insider — Moonshot AI hits $35B after $3.5B round on K3 momentum](https://theaiinsider.tech/2026/07/29/moonshot-ai-hits-35b-valuation-after-3-5b-funding-round-on-k3-momentum/)
- [Reuters via Investing.com — DeepSeek to raise at $74B valuation ahead of onshore IPO](https://www.investing.com/news/stock-market-news/chinas-deepseek-to-raise-fresh-capital-at-74-billion-valuation-ahead-of-onshore-ipo-sources-say-4799575)
- [Bloomberg — DeepSeek suspends fundraising after viral posts (Jul 25, 2026)](https://www.bloomberg.com/news/articles/2026-07-25/deepseek-said-to-tell-backers-of-funding-pause-after-viral-posts)
- [Fortune — DeepSeek tells backers of funding pause after viral posts](https://fortune.com/2026/07/25/deepseek-liang-wenfeng-backers-fundraising-pause-viral-posts-investors/)
- [TNW — DeepSeek pauses second fundraising round after leaked investor comments](https://thenextweb.com/news/deepseek-funding-pause-viral-posts-liang-wenfeng)
- [PYMNTS — DeepSeek revenue nears $500M as it eyes IPO](https://www.pymnts.com/news/artificial-intelligence/2026/deepseek-revenue-nears-500-million-as-chinese-ai-startup-eyes-ipo/)
- [Crunchbase News — China and AI lead Asia's startup funding to multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
