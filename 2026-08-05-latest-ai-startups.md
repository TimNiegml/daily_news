# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-08-05*

This edition covers AI startups that launched or raised **since the 2026-07-10
edition**. As before, the format is: what the company says the problem is, then
the harder question — **is that the *true* problem?** Is it real, durable, and
actually the binding constraint, or is it a framing built for the funding cycle?

> Previously covered (2026-07-10): Etched, Prometheus, StitcherAI, Moonshot AI,
> DeepSeek, Zhipu. Not repeated here.

**Context for this edition:** the money is still enormous, but the mood has
turned. AI startup valuations are reportedly **down ~23% from their Q3-2025
peak**, Series B rounds are **down ~34% YoY**, and Sequoia's 2026 thesis now
demands "clear unit economics within 18 months, not just engagement metrics."
Global AI investment runs ~**$400B/yr against ~$100B of actual AI revenue**.
That gap is the lens for everything below.

---

## 🇺🇸 United States

### 1. Enigma — "the interface, not the AI, is the robotics bottleneck"

**What's new:** Out of stealth **July 27, 2026** with a **$71M seed** co-led by
Index Ventures and Ribbit Capital (Conviction/Sarah Guo participating) — a
robotics lab less than a year old.

**Stated problem:** Robot *capability* isn't what's blocking adoption — the
**human↔machine interface** is. Controlling a robot should be as intuitive as
turning a car's volume knob. Enigma is opening 100+ of its robots (hangars in
Israel and California) to control by anyone on the internet — drawing, sword
fighting, simple chemistry.

**Deep dive — is it the true problem?**
- **The real constraint underneath it:** Physical-AI foundation models are
  starved of real-world interaction data. 2026 estimates put total high-quality
  robotic interaction data at roughly **500K hours**, against a requirement
  measured in **billions of hours**. Every hour of teleop data today needs a
  human + a robot + a facility — **a cost curve that cannot scale.** That is a
  hard, quantifiable, non-narrative bottleneck.
- **What the framing gets right:** the public-robot stunt isn't a stunt. If
  strangers on the internet can usefully drive robots, Enigma converts a
  *linear, staffed* data-collection cost into something closer to a
  crowd-sourced one. The interface is the *lever* on the data problem.
- **The catch:** internet-crowd teleop data is not the same *distribution* as
  task-relevant industrial data. Sword-fighting hours are cheap; hours of
  correct, safe, commercially valuable manipulation are not. Volume ≠ value —
  the same mistake early autonomous-driving fleets made with raw mileage.
- **Verdict:** ✅ **True problem, correctly identified** (data scarcity), with a
  clever attack on it. ⚠️ The open question is data *quality/relevance*, not
  data quantity. Watch whether they publish task-completion metrics, not hours.

### 2. Arrakis — agentic AI for factories, not for office work

**What's new:** Exited stealth **July 22, 2026**. London/Paris, ~7 months old.
**$38M total** ($30M Series A led by Blossom Capital + $7.5M Accel seed at
~**$140M post**). Angels include Datadog's CEO and OpenAI's head of business
products.

**Stated problem:** AI's biggest payoff is in **aerospace, energy, logistics,
manufacturing** — supply chains and factories — not in yet another office
copilot. It sells an agentic "operating system" for industrial enterprises.

**Deep dive — is it the true problem?**
- **The strongest evidence in this whole edition:** **five paying customers
  including NYSE-listed enterprises**, and one client reportedly cut
  **procurement cycle times by 90%**. At 7 months old, that is a validated pain
  point, not a thesis.
- **Why the framing is probably right:** the MIT finding that **95% of
  enterprise GenAI pilots showed no measurable profit impact** is largely a
  *knowledge-work* result. Industrial workflows (procurement, scheduling,
  logistics) have hard, measurable baselines — cycle time, scrap, downtime — so
  ROI is provable rather than vibes-based. That's exactly what a
  unit-economics-demanding market rewards.
- **The catch:** industrial software is a *slow, per-customer, integration-heavy*
  business. Five logos is proof of pain, not proof of scalability. The risk isn't
  "wrong problem," it's "right problem, services-shaped margins."
- **Verdict:** ✅ **True problem, best-evidenced in this edition.** ⚠️ Scaling
  risk, not thesis risk.

### 3. The AI-agent identity cluster — Oak, Neo, Glow

Three well-funded launches in a single week, all circling the same claim:

| Startup | Date | Raised | Pitch |
|---|---|---|---|
| **Oak** (Israel) | Jul 15–16 | $60M seed (Accel, Greylock, CRV) | AI-native "Identity Operating System" for human + machine + agent identities |
| **Neo** (US-Israel) | Jul 20 | $100M seed+A (a16z, Bessemer, Craft) | Control/secure enterprise AI software and agents |
| **Glow** (ex-Meta/Snowflake) | Jul 22 | $180M Series A at **$1.2B** | Endpoint security rebuilt for the AI era |

**Stated problem:** Enterprises can no longer answer basic questions about their
own systems — *which agents are running, who owns them, what can they reach, and
can we revoke them before an automated action does damage?* Legacy identity
governance assumed identities were humans who log in, not software that acts
autonomously at machine speed.

**Deep dive — is it the true problem?**
- **Real:** Gartner projects AI agents in **40% of enterprise applications by
  end-2026, up from <5% in 2025**. An 8× expansion in non-human actors, each
  holding credentials, is a genuine and *structural* control-plane gap. Agents
  break the core assumption of every existing IAM product — that an identity
  corresponds to a person.
- **The skeptical read:** identity is also **the most reliably fundable story in
  security**, and "AI agents make it worse" is the easiest 2026 upgrade to an
  existing pitch. Three near-identical launches in eight days, ~$340M
  pre-revenue, is a *funding-cycle* signature as much as a market signal — and
  the incumbents (Okta, CyberArk, Microsoft Entra) can ship agent identity as a
  feature, not a rip-and-replace.
- **Verdict:** ⚠️ **Real problem, contested and probably over-funded.** The pain
  is authentic; what's speculative is that it's a *new category* rather than a
  feature of the existing one. Expect consolidation, not three winners.

### 4. Radical Numerics — "general biological intelligence"

**What's new:** Launched with a **$50M seed** (announced mid-June 2026, still
leading August roundups), led by Emergence Capital with Obvious Ventures,
Triatomic, Factory, First Spark, and Patrick Collison. Founded by researchers
behind AI-generated DNA work.

**Stated problem:** Biology's AI tools are **single-task and siloed** — one model
for protein structure, another for genomics — and none can reason across DNA,
RNA, and proteins *in one system*. Radical Numerics wants a multimodal model
that can **read, write, and design** across biology, aimed at cancer
diagnostics, drug-target ID, and biodefense.

**Deep dive — is it the true problem?**
- **Real part:** the fragmentation is genuine, and the "one model across
  modalities" bet is the same bet that worked in language and vision. The dual
  human-health + biodefense framing is also a live strategic concern, not a
  bolt-on.
- **The catch:** in biology the binding constraint has historically been **wet-lab
  validation throughput and data quality**, not model architecture. A model that
  can *design* across modalities still faces a physical loop that runs in months.
  "Generality" also risks being a benchmark property rather than a clinical one —
  cross-modal reasoning is easy to demo and very hard to translate into an
  approved asset.
- **Verdict:** ⚠️ **Real fragmentation, unproven that it's the *binding*
  constraint.** The honest test is not benchmarks but validated designs. Judge in
  years, not quarters.

---

## 🇨🇳 China

Headline numbers: H1 2026 Chinese AI financing **exceeded ¥300B — more in six
months than all of 2025**, with AI taking ~**48.6%** of all VC dollars. LLMs
still dominate (DeepSeek + StepFun + Moonshot ≈ **¥93B**, ~30% of the market).
But the *new* money is going somewhere else.

### 1. 墨奇智能 (Moqi Intelligence) — record embodied-AI angel round

**What's new:** Announced **July 2026**: an **angel series of over ¥1B**
(~$140M) co-led — unusually — by **Alibaba and Tencent together**, with
Guanghe, Lanchi, Legend Capital and ~10 other top-tier firms. Post-money
valuation **over ¥7B** (~$1B). This is the **largest publicly disclosed
first round in China's embodied-AI sector**. The company is roughly a year old
(sources differ: 成立于 2025-08 vs. early 2026), founded by iMile co-founder
高文礼.

**Stated problem:** Build a **general-purpose home robot capable of autonomous
evolution** — a "super terminal" for the household with global physical
understanding. Full-stack in-house: embodied foundation model, world model,
VLA (vision-language-action) model, bipedal humanoid hardware, and motion
control.

**Deep dive — is it the true problem?**
- **What's real:** Chinese labour demographics make home/elder care a genuine,
  enormous, durable demand. And full-stack integration is a defensible answer to
  a real technical fact — perception, planning, and actuation co-evolve, so
  splitting them across vendors loses information.
- **What isn't:** **a $1B valuation at angel stage for a company with no
  shipped product.** "General-purpose home robot" is the single hardest
  unsolved problem in robotics — unstructured environments, safety around
  children and elderly, and a consumer price point simultaneously. Every prior
  generation of home-robot ambition collapsed into one narrow appliance
  (vacuums). Full-stack *everything* at a year old also means burning capital on
  five hard problems before validating one.
- **The tell:** the round is remarkable for **who** invested (Alibaba and Tencent
  rarely co-lead) more than for **what** was built. Strategic positioning by two
  platform giants who cannot afford to miss embodied AI is not the same as
  product validation.
- **Verdict:** ⚠️ **Real long-term demand, wildly premature pricing.** The
  problem is true; the *timeline implied by the valuation* is not.

### 2. The "world model" gold rush — the clearest case of a false problem

**What's new:** By July 2026, **30+ Chinese startups** market themselves around
"world models," having raised a cumulative **>¥26B**; **7 are already
unicorns**; **85% were founded after 2023**. Examples: 极佳视界 valued at ¥20B in
three months; 卜拉格科技 at **¥13.5B one month after founding**; Manifold AI —
six rounds in a year; 千寻智能 raised >¥4.5B in three months; 自变量机器人 closed
four rounds in two months. Early-stage valuations in the track now *start* at
~¥1.5B.

**Stated problem:** Robots and agents can't generalize because they lack an
internal model of physics and causality. A "world model" would let them predict
consequences and train in simulation, solving the real-data scarcity problem
(the same bottleneck Enigma is attacking from the interface side).

**Deep dive — is it the true problem?** This is where the deep dive earns its
keep. **The underlying problem is real. The category is not.**
- **Nobody agrees what the term means.** LeCun says a world model must be JEPA —
  latent-space, non-generative. NVIDIA says Physical AI *is* world models. World
  Labs says spatial intelligence is. As one Chinese analysis put it bluntly: the
  only consensus is that **the term is good for fundraising**.
- **The damning number:** of ~100 companies claiming to work on world models,
  **at most 3–5 are actually doing pretraining.** The rest are, per industry
  reporting, **older projects rebranded into the hot track** to catch the round.
- **Benchmark theatre:** through H1 2026, a new company announced a "global
  first" on some benchmark roughly **every one to two months** — a pattern that
  says more about marketing cadence than about progress.
- **Timeline honesty:** practitioners place world models at roughly the
  **2018–2019 GPT stage**, with commercial deployment **5–10 years out**. That is
  wholly incompatible with ¥13.5B valuations one month after incorporation.
- **Verdict:** ❌ **The stated problem is real; the market around it is mostly
  narrative.** This is the textbook signature — an undefined term, an
  unfalsifiable claim, a benchmark treadmill, and valuations set by founder
  pedigree (investors openly prefer top-university researchers and post-2000
  founders) rather than evidence. Expect the 3–5 real pretraining labs to
  survive and most of the other ~95 to be quietly re-labelled again.

### 3. Also notable
- **逸文科技** reached unicorn status; **墨奇智能** drew the rare Tencent–Alibaba
  joint bet (above).
- **World models** attracted **¥9.7B into just 6 early-stage companies** — the
  largest single consensus among early-stage Chinese investors this cycle.

---

## Bottom line: which "problems" are the true ones?

| Startup | Stated problem | Is it the *true* problem? |
|---|---|---|
| **Arrakis** 🇺🇸 | AI's payoff is industrial, not office | ✅ **Strongest** — 5 paying customers, 90% cycle-time cut, measurable ROI |
| **Enigma** 🇺🇸 | Robot *interfaces* block adoption | ✅ Real (data scarcity: 500K hrs vs. billions needed); ⚠️ quality ≠ quantity |
| **Oak / Neo / Glow** 🇺🇸 | Agents break enterprise identity | ⚠️ Real pain (5%→40% agent adoption), but likely a *feature*, not 3 categories |
| **Radical Numerics** 🇺🇸 | Biology AI is siloed per-task | ⚠️ Real fragmentation; unproven it's the *binding* constraint (wet-lab is) |
| **墨奇智能** 🇨🇳 | General-purpose home robot | ⚠️ Real demand, premature pricing — $1B pre-product |
| **世界模型 track** 🇨🇳 | Robots lack physical/causal models | ❌ Real problem, **fake category** — 3–5 of ~100 do actual pretraining |

### The pattern this month

Three signals separate the true problems from the funded ones:

1. **Measurable baselines beat impressive demos.** Arrakis wins this edition on
   the least glamorous evidence available — procurement cycle time. Where a
   customer can compute ROI, the 95%-of-pilots-fail statistic doesn't apply.
2. **Data scarcity is the real bottleneck in embodied AI — and it's being
   attacked from two directions.** Enigma goes at it through *interfaces*
   (cheaper real data); China's world-model track goes at it through *simulation*
   (synthetic data). Enigma's version is falsifiable; most of the other one isn't.
3. **When a term has no agreed definition, that's the tell.** Last month's tell
   was *leading with valuation instead of the problem* (Prometheus, Zhipu). This
   month's is sharper: **an undefined category name is a fundraising instrument.**
   "World model" in 2026 is doing exactly what "AI-native" and "agentic" did
   before it — and the ¥26B behind it is priced as if the definitional problem
   were already solved.

The market is already correcting for this (valuations −23%, Series B −34%,
18-month unit-economics tests). The companies solving true problems will barely
notice. The ones solving narrative problems are about to.

---

### Sources
- [TechCrunch — Enigma raises $71M to make controlling a robot as easy as adjusting the volume](https://techcrunch.com/2026/07/27/enigma-raises-70m-to-make-controlling-a-robot-as-easy-as-adjusting-the-volume/)
- [Unite.AI — Enigma emerges from stealth with $71M for robot interfaces](https://www.unite.ai/enigma-emerges-from-stealth-with-71m-for-robot-interfaces/)
- [TechTimes — Enigma's thesis: robot interfaces, not raw AI, are the adoption bottleneck](https://www.techtimes.com/articles/321769/20260728/enigma-raised-71m-thesis-robot-interfaces-not-raw-ai-are-adoption-bottleneck.htm)
- [Fortune — Arrakis emerges from stealth with $38M to bring AI to industry](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [TNW — Arrakis emerges from stealth with $38M for factories and supply chains](https://thenextweb.com/news/arrakis-ai-startup-38-million-stealth-industrial)
- [TechCrunch — Oak steps out of stealth to fix the identity mess AI agents are making worse](https://techcrunch.com/2026/07/15/backed-by-60m-in-funding-oak-steps-out-of-stealth-to-fix-the-identity-mess-that-ai-agents-are-making-worse/)
- [SecurityWeek — Neo emerges from stealth with $100M to control and secure enterprise AI software](https://www.securityweek.com/neo-emerges-from-stealth-with-100m-to-control-and-secure-enterprise-ai-software/)
- [eWeek — Neo launches with $100M as AI agents test enterprise identity controls](https://www.eweek.com/news/neo-ai-agent-security/)
- [TechCrunch — Glow emerges from stealth at $1.2B to challenge endpoint security in the AI era](https://techcrunch.com/2026/07/22/glow-emerges-from-stealth-at-1-2b-valuation-to-challenge-endpoint-security-in-the-ai-era/)
- [Calcalist CTech — Why investors poured $340M into three Israeli cyber startups](https://www.calcalistech.com/ctechnews/article/r1lna31hzx)
- [BusinessWire — Radical Numerics launches with $50M seed to build general biological intelligence](https://www.businesswire.com/news/home/20260615558179/en/AI-Lab-Radical-Numerics-Launches-with-$50M-Seed-Round-To-Build-General-Biological-Intelligence)
- [Fortune — The researchers who built AI-generated DNA just raised $50M to reinvent biology](https://fortune.com/2026/06/15/exclusive-ai-dna-radical-numerics-eric-nguyen-biology-biodefense-drug-discovery/)
- [投资界 — 估值超70亿，墨奇智能完成超10亿元天使轮系列融资](https://news.pedaily.cn/202607/565900.shtml)
- [虎嗅 — 阿里腾讯联手领投墨奇智能超10亿元，具身智能赛道融资纪录刷新](https://www.huxiu.com/article/4879350.html)
- [虎嗅 — 2026年世界模型赛道融资超百亿，但真正做预训练的公司仅3-5家](https://www.huxiu.com/article/4880106.html)
- [钛媒体 — 3个月狂吸百亿，世界模型打响2026生死卡位战](https://www.tmtpost.com/8057843.html)
- [新浪科技 — 我们梳理了中国所有世界模型公司：6条技术路线](https://finance.sina.com.cn/tech/roll/2026-06-22/doc-iniehscr7027035.shtml)
- [36氪 — 上半年VC的钱一半投向了AI，30家公司融了超1700亿元](https://36kr.com/p/3879665206407427)
- [21财经 — AI融资周报：逸文科技跻身独角兽，墨奇智能获腾讯、阿里联合押注](https://m.21jingji.com/article/20260714/herald/50bb94bd827885da89f5fcc9beff6720.html)
- [Second Talent — Top 100 AI startup funding & investment statistics (Aug 2026)](https://www.secondtalent.com/resources/ai-startup-funding-investment/)
- [Perspective Labs — Is the AI bubble about to burst? The numbers behind the hype](https://perspectivelabs.org/is-ai-bubble-about-to-burst/)
- [Global Venturing — AI bubble: corporate investors cautiously take bets as crash forecasts grow](https://globalventuring.com/corporate/energy-and-natural-resources/ai-bubble-corporate-investors-cautiously-take-bets-as-crash-forecasts-grow/)
