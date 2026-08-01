# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-08-01 · covering the July 2026 cohort*

This edition covers the newest AI startups to launch or raise in the US and
China during July 2026. For each, it states the problem the company *says* it
solves, then applies a consistent truth test:

> **1. Does the pain exist today, without the startup having to create it?**
> **2. Is AI actually the binding constraint — or is the real blocker capex,
>    regulation, reliability, or distribution?**
> **3. Could an incumbent close it as a feature rather than a company?**

A problem that passes all three is a *true* problem. One that only passes the
first is usually a real pain someone else will capture.

---

## The one-line summary of July 2026

Capital rotated hard into **physical / industrial AI** and into **the mess that
AI agents create inside enterprises**. Almost nothing new and large was funded
for knowledge-worker productivity. The headline number of the month —
**$1.7B into Travis Kalanick's Atoms** — is a robotics/industrial bet, not a
software one.

---

## 🇺🇸 United States

### 1. Atoms (Travis Kalanick) — $1.7B led by a16z, July 22

**What's new:** The largest AI round of the month. Uber's co-founder raised
**$1.7B** (a16z leading, Ben Horowitz joining the board) for a physical
automation company organized into three divisions: **Atoms Food, Atoms Mining,
Atoms Transport**. Kalanick frames it as an OEM building "atoms-based
computers," completing the "bits-to-atoms story arc we started at Uber."

**Stated problem:** Software never reached the parts of civilization that
actually make, move, and store physical things. AI + sensors + robotics can
finally automate them.

**Deep dive — is it the true problem?**
- **Test 1 (pain exists): ✅** Food production, mining, and freight are
  genuinely under-automated, labor-constrained, and margin-thin. Nobody invented
  this pain.
- **Test 2 (is AI the constraint): ⚠️ This is the weak link.** In mining and
  food processing the binding constraints are usually **capital cost per
  deployed unit, uptime, safety certification, and permitting** — not model
  intelligence. A mine doesn't fail to automate because its perception stack is
  10% too dumb; it fails because the machine costs $2M, has to survive dust and
  vibration for a decade, and a stoppage costs more than the labor saved.
- **Test 3 (incumbent feature): ✅ passes** — Caterpillar/John Deere can't
  become a software company overnight, so there is real room.
- **Verdict: a real problem, attacked from the most capital-punishing angle
  available.** Choosing to be an **OEM** rather than an intelligence layer means
  accepting hardware margins, inventory, and manufacturing risk. Three
  unrelated verticals (food, mining, transport) at once is a founder-conviction
  structure, not a focus structure. The $1.7B is priced on Kalanick's ability to
  operate at scale, not on evidence that AI is what unlocks these sectors.

### 2. Arrakis — $38M total ($30M Series A led by Blossom Capital), July 22

**What's new:** A **seven-month-old** London/Paris startup building an AI
"operating system" for industrial companies. Model-agnostic (starts on OpenAI
and Anthropic models, migrates workloads to open-source), and deploys
**forward-deployed AI engineers who embed on customer sites** in aerospace,
energy, logistics, manufacturing. Accel led the earlier $7.5M seed.

**Stated problem:** CEO Rafael Quintanilla: *"Most AI investment to date has
targeted the 30% of workers behind a desk. The real ROI lies in the 70% running
industrial operations."* The specific pain is the **"last mile"** — why most
industrial AI pilots never reach production.

**Deep dive — is it the true problem?**
- **Test 1: ✅ Strongly.** Pilot-purgatory in industrial AI is one of the
  best-documented failure patterns in enterprise software. The data is stranded
  in SCADA/MES/ERP systems, the domain knowledge is in people's heads, and the
  model is the easy part.
- **Test 2: ✅** Here the constraint genuinely *is* the intelligence layer plus
  the integration work — not capex, because Arrakis sells into machines that
  already exist.
- **Test 3: ⚠️** Palantir has run this playbook (forward-deployed engineers into
  industrial ops) for a decade, and every large SI wants this budget.
- **Verdict: the sharpest problem statement in the cohort — and the honest risk
  isn't the thesis, it's the business model.** Forward-deployed engineers
  produce revenue that looks like consulting. The real question for Arrakis is
  whether the seventh deployment costs 20% of the first, or 80%. That ratio,
  not the thesis, determines whether this is a product company. Seven months old
  is far too early to know.

### 3. Oak — $60M seed, July 15

**What's new:** Tel Aviv/SF, founded late 2025, out of stealth with a **$60M
seed** co-led by **Accel, Greylock, and CRV**. Building an "AI-native Identity
Operating System": one control plane covering **human, AI, and machine
identities**, with an AI connector framework that maps granted access against
*actual app usage* and revokes stale permissions **continuously** instead of at
quarterly access reviews. Founded by **Shai Morag** — three prior exits
(Integrity-Project → Mellanox/NVIDIA, Secdo → Palo Alto Networks, Ermetic →
Tenable) — with Tal Marom (ex-Tenable, Salesforce) as CPO.

**Stated problem:** Identity governance was designed for humans who log in a few
times a day. Agents authenticate constantly, act with delegated privilege, and
multiply faster than anyone can review.

**Deep dive — is it the true problem?**
- **Test 1: ✅ Emphatically.** This is a *second-order* problem — created by AI
  adoption that has already happened. Non-human identities outnumbering human
  ones in the enterprise is a measured fact, not a forecast. Demand here is
  pulled, not pushed.
- **Test 2: ✅** The blocker really is that the tooling assumes periodic human
  review.
- **Test 3: ⚠️ The genuine risk.** Okta, Microsoft Entra, CyberArk and SailPoint
  all want this to be a feature of what they already sell, and they own the
  distribution.
- **Verdict: the truest problem on the US list, with the least certain company
  around it.** Note the founder pattern — Morag's last three companies were all
  acquired by the adjacent incumbent. That's not a criticism; it may be the
  actual plan, and it's a rational response to Test 3.

### 4. Glow — $180M at a $1.2B valuation, July 22

**What's new:** Out of stealth as an instant unicorn. Led by **Sequoia,
Cyberstarts, Greenoaks, Redpoint**, with Index, Lux and others. Founded by
**Roi Tiger** (ex-Meta VP of engineering) with ex-Snowflake security strategy
head Omer Singer and ex-Claroty R&D VP Ophir Arie. "Prevention-first" endpoint
security for an era when employees *and autonomous AI systems* both operate
inside the network.

**Deep dive — is it the true problem?**
- **The real part:** Two things genuinely changed at the endpoint. Agents now
  execute code on user machines **with the user's privileges**, which breaks the
  identity assumption underneath EDR alerting; and AI has collapsed the cost of
  producing novel binaries, which erodes anything leaning on
  seen-it-before signatures.
- **The catch:** Endpoint is the single most incumbent-dominated category in
  security — CrowdStrike, SentinelOne, and a Microsoft Defender that is
  effectively free with the license the customer already bought. "AI era" is
  doing heavy positioning work here, and $1.2B pre-revenue is priced on the
  founding team's résumés.
- **Verdict: a real shift, but a category where being right about the problem
  has historically not been enough.** Watch for named production customers, not
  more architecture posts.

### 5. Enigma — $71M seed, July 27 *(the most contrarian bet of the month)*

**What's new:** Index Ventures and Ribbit Capital co-led a **$71M seed** (Sarah
Guo's Conviction also in) for a hardware-agnostic robot **intelligence and
interface** layer. Co-founded by **Jonathan Jacobi** — Microsoft's youngest-ever
employee — and Gal Niv. They launched the first live public robotics
experience: anyone online can drive real robots in hangars in Israel and
California, painting, sword-fighting, and mixing chemistry flasks.

**Stated problem:** The bottleneck in robot adoption is **not raw AI capability
or hardware** — it's that telling a robot what you want is still hard. Make
controlling a robot as easy as adjusting the volume.

**Deep dive — is it the true problem?**
- **Why it's interesting:** It's genuinely non-consensus. Everyone else in
  robotics is funding capability; Enigma is funding the interface.
- **Why it may be premature:** Interface becomes the bottleneck only *after*
  capability is sufficient. Today most robot deployments still fail on
  **dexterity, generalization, and reliability**, not on the human's inability to
  express intent. If capability is the actual gate, a better interface is a 2029
  problem funded in 2026.
- **On the demo:** a public robot playground is real, verifiable evidence that
  *something* works — and it is also excellent marketing. Sword-fighting and
  painting are low-consequence, low-precision tasks. The interface thesis gets
  tested when the task has a cost of failure.
- **Verdict: a bet on being early to a problem that isn't binding yet.** High
  variance, and honestly labeled as such by its own framing.

### 6. Pilot Protocol — $4.5M seed (Version One Ventures), July 27

A network where AI agents discover each other, establish trust, exchange
services, and eventually pay each other without human setup. **The coordination
problem is real**, but protocol-layer startups face the oldest question in
standards: whoever sets the standard rarely captures the value, and MCP-style
open standards plus incumbent payment rails are converging on the same
territory. Too early to judge; the problem is genuine.

### Also worth noting
- **Agon** (London, July 29, $30M) — European sovereign AI infrastructure for
  training defence models. The problem here is **geopolitical, not technical**,
  which makes it durable for as long as the politics hold.
- ⚠️ **A data-hygiene note:** several July funding roundups list **Rhoda AI**
  ($450M Series A, $1.7B valuation, video-predictive robot control) as a July
  launch. It actually exited stealth **March 10, 2026**. Aggregator feeds
  recycle old rounds into current months — verify dates against primary sources.

---

## 🇨🇳 China

### 1. PsiBot (千寻智能) — ~$100M at a $1.48B valuation, July 23

**What's new:** Founded only in **2024**, PsiBot has now raised roughly **$300M
total**, with the latest round led by carmaker **Chery Automobile** alongside
**Lens Technology**. China's newest embodied-AI unicorn.

**Stated problem:** CEO Wang Qibin deliberately targets the *unglamorous* end of
embodied AI — **logistics automation and dexterous manipulation** — instead of
humanoids running marathons at trade shows. The strategic claim is bigger than
the product: **the defensible position in robotics is the software brain, not
the body.** PsiBot wants to license a VLA (vision-language-action) /
world-model intelligence layer to *any* robot maker.

**Deep dive — is it the true problem?**
- **The strategically correct part: ✅** In China specifically, robot hardware
  commoditizes at a speed that has no Western equivalent — Chery is already
  retailing a humanoid around $41K. If bodies race to zero margin, the brain is
  the only place value can accumulate. That reasoning is sound, and choosing
  logistics over spectacle is a mark of an operator, not a showman.
- **The technical catch: ⚠️** "Hardware-agnostic brain" is a 2030 abstraction
  being sold in 2026. Today's best manipulation policies are **co-designed with
  a specific morphology, actuator, and sensor stack**; transfer across embodiments
  remains an open research problem, not a product feature. The licensing model
  assumes a portability that doesn't reliably exist yet.
- **The structural catch: ⚠️** Being funded by a carmaker and a components
  supplier delivers real channel and supply chain — and also quietly makes you
  a captive supplier. "License to any robot maker" is harder when your lead
  investor builds robots.
- **Verdict: the best-reasoned strategy in this edition, one layer of technical
  reality ahead of itself.** The problem is true; the timing of the abstraction
  is the bet.

### 2. AIsphere / PixVerse — ¥2.98B (~$439M) Series C led by Alibaba, July 15

**What's new:** Alibaba led a round bringing AIsphere's Series C to **¥2.98B
(~$439M)**, valuing it above **$2B**. Founded by **Wang Changhu** (ex-Microsoft,
ex-ByteDance). Its **PixVerse** product has passed **150M users**; in January
2026 it shipped **PixVerse R1**, billed as the first general-purpose real-time
world model at 1080p.

**Stated problem:** Build interactive **world models** — AI that simulates and
responds to a visual world in real time — as the foundation for video, games,
and eventually embodied agents.

**Deep dive — is it the true problem?**
- **Two different companies wearing one label.** The *stated* problem is world
  models. The *actual revenue* is consumer AI video generation. Those have
  different customers, different moats, and different economics.
- **The number that matters:** reporting puts AIsphere's revenue at roughly
  **one-tenth of its leading rival's**, against 150M users. That gap is the
  whole story — consumer video gen converts poorly, prices under competitive
  pressure, and is being attacked by **ByteDance (Seedance)** and **Kuaishou
  (Kling)**, who own distribution AIsphere has to buy.
- **Why Alibaba is really writing the check: ⚠️** This round is best read as
  **strategic, not financial** — Alibaba, Tencent, and Baidu are all buying
  positions in world-model startups to close a multimodal gap against ByteDance.
  When the marginal buyer is a strategic filling a hole in its own stack, the
  valuation stops being a verdict on the problem.
- **Verdict: the world-model framing is real research and also the strategic
  story that justifies the price.** The business underneath is a
  consumer-video-gen company in a distribution war it does not control.

### 3. Kling AI — $2.8B round at ~$15B pre-money, July 2

Alibaba and Tencent both joined a **$2.8B** financing for Kuaishou's **Kling**.
Note what this means alongside the AIsphere round: **Alibaba funded both sides**
of China's AI video race within two weeks. That is index investing in a
category, not conviction in a company — and it's a fair signal that even the
strategics don't know which video model wins.

### 4. DeepSeek and Moonshot — the liquidity turn

- **DeepSeek** has begun **IPO preparations**, potentially filing in 2026 for a
  2027 debut, and is weighing a further round only weeks after a reported **$7B**
  raise.
- **Moonshot AI (Kimi)** is reportedly preparing a **Hong Kong listing within
  six months** and closing a round at **just over $30B**.

**Deep dive:** The interesting thing isn't either company — it's the **regime
change**. China's frontier-model question has moved from *"can we build it?"* to
*"can we exit it?"* Public listing forces audited revenue disclosure, which is
the most useful thing that could happen to a sector where private valuations
have been set by strategic investors and state-linked funds. The IPO rush is
simultaneously **the healthiest development in Chinese AI this year** and a
reliable late-cycle signal. Q2 2026 pushed Asian startup funding to a multiyear
peak, led by China and AI — that peak and this liquidity rush are the same
event viewed from two ends.

---

## Scorecard

| Startup | Country | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **Oak** | 🇺🇸 | Identity governance breaks when agents outnumber humans | ✅ **Truest problem here** — second-order, demand already exists. ⚠️ Incumbents want it as a feature |
| **Arrakis** | 🇺🇸 | Industrial AI dies in the last mile | ✅ Sharpest thesis. ⚠️ Business model may be consulting in disguise |
| **PsiBot** | 🇨🇳 | Value in robotics sits in the brain, not the body | ✅ Best-reasoned strategy. ⚠️ Cross-embodiment transfer isn't solved yet |
| **Atoms** | 🇺🇸 | Software never reached physical industry | ✅ Real pain. ⚠️ AI isn't the binding constraint — capex and uptime are |
| **Glow** | 🇺🇸 | Endpoint security assumes a human at the keyboard | ✅ Real shift. ⚠️ Most incumbent-dominated category in security |
| **Enigma** | 🇺🇸 | The bottleneck is the human-robot interface | ❓ Non-consensus and possibly right — but not binding yet |
| **AIsphere** | 🇨🇳 | Interactive world models | ⚠️ Stated problem ≠ actual business; revenue ~1/10 of rival |
| **Pilot Protocol** | 🇺🇸 | Agents can't discover, trust, or pay each other | ✅ Real coordination gap. ❓ Standards rarely capture value |
| **Agon** | 🇬🇧 | Europe needs sovereign defence-AI training infra | ✅ Durable while the politics hold |

---

## What the month actually says

**1. "AI's payoff is in the physical world" is the consensus — and consensus is
not the same as truth.** Arrakis's line (30% at desks, 70% in operations) is
now the thesis behind Atoms, PsiBot, Enigma, and Rhoda. It contains a real
insight. But notice the alternative explanation: office-work AI is **saturated,
incumbent-owned, and cheap to switch away from**, so capital rotated to where
competition is thinner. *Thinner competition* and *more binding problem* are
being treated as the same claim. They aren't. Physical AI is harder to fund
*and* harder to make work — the returns have to clear a much higher capex bar.

**2. The most reliable problems this month are the second-order ones.** Oak,
Glow, and Pilot Protocol all solve problems **created by AI adoption that has
already occurred**. That is the strongest form of a true problem: demand is
pulled by something observable today, not predicted for a future that has to
arrive on schedule. Every physical-AI bet here requires a forecast; the agent
infrastructure bets require only that current adoption doesn't reverse.

**3. Watch a term become a funding category, then check what's underneath it.**
"World model" now covers PsiBot (robot manipulation policies) and AIsphere
(consumer video generation) — two businesses with almost nothing in common,
raising against the same word. When a technical term starts appearing in every
term sheet, it has stopped describing the technology and started describing the
market's appetite.

**4. The reliable tell hasn't changed.** Last month it was: *when a launch
leads with its valuation instead of its problem, that's the tell.* This month
it holds — Glow's headline was the $1.2B, not the architecture; Atoms's was
$1.7B, not the deployment. Arrakis and Oak led with the problem. That's the
better sign, and both raised an order of magnitude less.

---

### Sources
- [TechCrunch — Travis Kalanick's robotics company raises $1.7B, led by a16z](https://techcrunch.com/2026/07/22/travis-kalanicks-robotics-company-raises-1-7b-led-by-a16z/)
- [PYMNTS — Kalanick's Atoms secures $1.7B to build physical AI](https://www.pymnts.com/news/artificial-intelligence/2026/uber-co-founder-kalanicks-atoms-secures-1-7-billion-to-build-physical-ai/)
- [Crunchbase News — The Week's 10 Biggest Funding Rounds: Physical AI startup Atoms leads](https://news.crunchbase.com/venture/biggest-funding-rounds-physical-ai-fintech-defense-atoms/)
- [Fortune — Arrakis emerges from stealth with $38M to bring AI to industry](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [TheNextWeb — Arrakis emerges from stealth to bring AI to factories and supply chains](https://thenextweb.com/news/arrakis-ai-startup-38-million-stealth-industrial)
- [TechCrunch — Oak steps out of stealth with $60M to fix the identity mess AI agents are making worse](https://techcrunch.com/2026/07/15/backed-by-60m-in-funding-oak-steps-out-of-stealth-to-fix-the-identity-mess-that-ai-agents-are-making-worse/)
- [PR Newswire — Oak raises $60M to build the AI-native identity operating system](https://www.prnewswire.com/news-releases/oak-raises-60m-in-seed-funding-to-build-the-ai-native-identity-operating-system-302826349.html)
- [TechCrunch — Glow emerges from stealth at $1.2B valuation](https://techcrunch.com/2026/07/22/glow-emerges-from-stealth-at-1-2b-valuation-to-challenge-endpoint-security-in-the-ai-era/)
- [SecurityWeek — Endpoint security firm Glow launches with $180M at $1.2B valuation](https://www.securityweek.com/endpoint-security-firm-glow-launches-with-180m-in-funding-at-1-2b-valuation/)
- [TechCrunch — Enigma raises $71M to make controlling a robot as easy as adjusting the volume](https://techcrunch.com/2026/07/27/enigma-raises-70m-to-make-controlling-a-robot-as-easy-as-adjusting-the-volume/)
- [Unite.AI — Enigma emerges from stealth with $71M for robot interfaces](https://www.unite.ai/enigma-emerges-from-stealth-with-71m-for-robot-interfaces/)
- [Tech Startups — Pilot Protocol emerges from stealth with $4.5M to build the internet for AI agents](https://techstartups.com/2026/07/27/pilot-protocol-emerges-from-stealth-with-4-5m-to-build-the-internet-for-ai-agents/)
- [Resilience Media — Agon emerges from stealth with $30M for European defence AI](https://resiliencemedia.co/agon-emerges-from-stealth-with-30m-to-build-ai-training-models-for-defence/)
- [Bloomberg — China's Psibot hits $1.48B valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [TheNextWeb — China's Psibot hits $1.48bn betting on 'world models'](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [Caixin Global — Alibaba leads $439M funding round for AI video startup AIsphere](https://www.caixinglobal.com/2026-07-15/alibaba-leads-439-million-funding-round-for-ai-video-startup-aisphere-102464241.html)
- [BigGo Finance — AIsphere Series C: valuation tops $2B, revenue one-tenth of top rival](https://finance.biggo.com/news/e088bc88-ab71-4e9e-a2b8-8a40ab1e474f)
- [Bloomberg — Alibaba, Tencent join $2.8B funding for Kling AI](https://www.bloomberg.com/news/articles/2026-07-02/china-s-kling-ai-raises-2-billion-to-expand-ai-video-operations)
- [Bloomberg — DeepSeek readies IPO filing in China, weighs new funding round](https://www.bloomberg.com/news/articles/2026-07-14/deepseek-mulls-new-funding-weeks-after-7-billion-round-ft-says)
- [Fortune — Moonshot, DeepSeek, and the great Chinese AI IPO rush](https://fortune.com/2026/07/23/moonshot-deepseek-great-chinese-ai-ipo-rush/)
- [Crunchbase News — China and AI lead Asia's startup funding to multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
- [The Robot Report — Rhoda AI exits stealth with $450M (March 2026, for date verification)](https://www.therobotreport.com/rhoda-ai-exits-stealth-with-450m-to-train-robots-from-video/)
