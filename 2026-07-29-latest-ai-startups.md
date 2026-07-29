# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-07-29*

Previous edition: [2026-07-10](./2026-07-10-latest-ai-startups.md)

This edition covers the newest AI startups and rounds from **mid-to-late July 2026**
in the US and China. For each, it states the problem the company claims to solve —
then does the harder part: **asking whether that is the *true* problem**, the real
and durable one, or a well-told story that fits the funding window.

Two things changed since the last edition:

1. **The money moved off the desk.** July's biggest US rounds went to the *physical*
   economy — factories, mines, logistics, robots — not to office copilots.
2. **China stopped raising and started listing.** Moonshot, DeepSeek, Kling and
   PsiBot all made moves that point at public markets rather than another private round.

---

## The macro number that reframes everything else

Global venture funding hit a record **$510B in H1 2026** — more than all of 2025
($440B). AI took **over 70% of all global startup capital in Q2**, up from ~50% a
year earlier.

**Deep dive:** the headline is misleading in a specific, important way.
**OpenAI and Anthropic alone accounted for $217B — 43% of *all* startup funding in
H1.** So "AI funding is booming" is, to a large extent, two companies raising
infrastructure-scale capital. Strip them out and the median AI startup is
competing for a much more ordinary pool. Keep this in mind for every valuation
below: the capital is real, but it is extraordinarily concentrated, and
concentration is what makes the *rest* of the market look frothier than it is.

---

## 🇺🇸 United States & Europe

### 1. Atoms (Travis Kalanick) — $1.7B for "physical AI"

**What's new:** Kalanick's **Atoms** raised **$1.7B** led by **a16z** (Ben Horowitz
joining the board), with Bain Capital, **Uber**, Fifth Wall, K5 Global, SV Angel and
others. It is the largest US AI round of the month. Atoms is the rebuilt City
Storage Systems — the parent of CloudKitchens, Otter, Lab37, Picnic and ProFood
Properties — after eight years of development.

**Stated problem:** Automate "the parts of civilization that software can't reach"
— food production, mining, transportation, and the industries that make, move and
store physical materials.

**Deep dive — is it the true problem?**
- **Real part:** The physical economy is where the GDP actually is, and it is
  genuinely under-automated. That's not a narrative; it's an accounting fact.
- **The usual failure mode:** Industrial AI startups normally die not because the
  model is bad but because they have **no data and no control of the environment**.
  Factory floors produce almost no usable digital exhaust, error costs are
  unforgiving, capex cycles run decades, and safety regulation gates deployment.
- **Why Atoms is different — and this is the key point:** Kalanick did not start
  with a model looking for a factory. He spent eight years **buying and operating
  the physical assets first** (kitchens, food processing, real estate). Atoms owns
  the environment it automates, which means it owns the data-generation loop.
- **Verdict:** ✅ **True problem, and unusually well-structured for it.** The risk
  isn't the thesis — it's whether owning the loop generalizes from food logistics
  to *mining and transport*, which is a very large leap across regulatory regimes
  and physics. $1.7B is being paid for that leap, not for the thesis.

### 2. Arrakis (London/Paris) — $38M, "AI's payoff is in industry, not the office"

**What's new:** A **seven-month-old** startup raised ~**$38M** in six months — a
$7.5M seed led by **Accel** (March) plus a **$30M Series A led by Blossom Capital**.
Individual backers include Datadog CEO Olivier Pomel and OpenAI's head of business
products, Olivier Godement.

**Stated problem:** Most AI investment targets the **30% of workers behind a desk**;
the real ROI is in the **70% running industrial operations**. Arrakis sells an AI
"operating system" that deploys agents into mission-critical aerospace, energy,
logistics and manufacturing workflows — explicitly attacking the **"last mile"**
that keeps AI pilots from reaching production.

**Deep dive — is it the true problem?**
- **The 30/70 framing is true and well-chosen.** Naming the last mile as the
  bottleneck is also correct — most industrial AI dies between pilot and production.
- **But it names the symptom, not the cause.** The last mile is hard because of
  data access, safety certification, union and liability structures, and 30-year-old
  control systems. Those are not problems an "operating system" layer solves; they
  are problems you solve one customer, one plant, one regulator at a time.
- **Compare to Atoms:** Atoms owns its plants. Arrakis must *persuade* incumbents to
  open theirs. That is the same true problem approached from the structurally weaker
  side — and it's why industrial software historically compounds slowly, as
  services-heavy, deployment-gated revenue.
- **Verdict:** ✅ **True problem, ⚠️ misdiagnosed bottleneck.** Expect real revenue
  but slow, lumpy, and more consultative than the "OS" framing implies. Seven months
  old with $38M is priced for software velocity in a business that moves at plant speed.

### 3. Enigma (Israel/California) — $71M seed for **how humans talk to robots**

**What's new:** A **$71M seed** — extraordinary for a company under a year old —
co-led by **Index Ventures** and **Ribbit Capital**, with Sarah Guo's **Conviction**
and researchers from OpenAI, Anthropic, xAI and Cognition participating.

**Stated problem:** Robots have gotten far more *capable* without getting more
*usable*. Enigma's bet is that the binding constraint is the **interface** — how a
person instructs a machine — not the hardware or the policy model. It builds
robot-agnostic software plus novel UIs, and has put **100+ robotic systems online
for public users** in hangars in Israel and California (drawing with a paintbrush,
sword-fighting, mixing flasks in chemistry experiments).

**Deep dive — is it the true problem?**
- **The contrarian claim is genuinely interesting.** Most robotics capital is going
  into bodies and foundation models. Enigma is arguing the field is compute-rich and
  interaction-poor, and that whoever defines the control layer owns the platform.
- **The open-fleet move is the smartest part** — and the most easily misread. It
  looks like a demo; it is actually **data acquisition**. Free public users generate
  exactly the scarce asset in robotics: real, unscripted human instruction paired
  with physical outcomes. That's a genuine loop, not a stunt.
- **Where I'd push back:** interface quality is a real constraint but almost
  certainly not the *binding* one today. Robots still fail at reliability and
  generalization far more often than at understanding intent. A better steering wheel
  doesn't help if the engine stalls. Enigma is betting on being right *early* about
  which constraint binds next — a timing bet more than a thesis bet.
- **Verdict:** ⚠️ **Real problem, contested priority.** $71M pre-product is paying
  for the team and the data loop, not for validated demand.

### 4. Oak — $60M seed for **identity when the users aren't human**

**What's new:** Out of stealth (Tel Aviv/SF) with **$60M seed** co-led by **Accel,
Greylock and CRV**, founded in 2026 by **Shai Morag** and **Tal Marom**. The product
is **generally available and already deployed with enterprise customers** — rare at seed.

**Stated problem:** Enterprise identity was built for humans logging into apps.
AI agents are now a fast-growing population of **non-human identities** that need
credentials, scoped permissions and audit trails — on top of an already fragmented
legacy IAM stack. Oak builds a live identity graph from raw evidence across every
identity type, human and machine.

**Deep dive — is it the true problem?**
- **This is the most concretely true problem in this edition.** It isn't a
  prediction — it's already happening. Every agent deployment creates service
  accounts, API keys and delegated permissions, usually provisioned ad hoc by
  developers, usually over-privileged, usually invisible to security teams. That's
  a measurable, present-tense mess.
- **The strongest evidence is commercial, not rhetorical:** GA with paying
  enterprise customers *at seed stage* means demand was validated before the round,
  which is the opposite of the pattern in most of this list.
- **The genuine risk is incumbency, not thesis.** Okta, Microsoft Entra and
  CyberArk all have the distribution and are all shipping non-human identity
  features. Oak's bet is that agent identity is architecturally different enough to
  need a new platform rather than a new module. That's the live question — and it's
  a fair one, since bolting machine identity onto human-centric IAM is exactly how
  the current fragmentation happened.
- **Verdict:** ✅ **True problem, validated demand, execution risk against incumbents.**

### 5. Glow — $180M Series A at a **$1.2B** valuation, pre-revenue-scale

**What's new:** Endpoint security startup **Glow** launched at **unicorn status** —
$180M all-equity Series A at **$1.2B**, led by **Sequoia, Cyberstarts, Greenoaks and
Redpoint**. Founders: **Roi Tiger** (9 years at Meta, ex-VP Engineering), **Omer
Singer** (ex-Head of Cybersecurity Strategy at Snowflake), **Ophir Arie** (ex-VP R&D
at Claroty). COO Emily Heath was a Wiz board member through its $32B Google acquisition.

**Stated problem:** Regular AI use on corporate devices — sanctioned or not — rose
from **15% to 45% in a single year**. Employees run local models, AI browsers and
agentic tools that read the screen, execute commands and exfiltrate context. Glow's
agents map devices, remove risky software and enforce policy automatically.

**Deep dive — is it the true problem?**
- **The 15%→45% statistic is the real asset here.** That's a genuine, fast-moving
  change in the endpoint threat surface, and agentic software running with user
  privileges is a legitimately new class of risk, not a repackaged old one.
- **But $1.2B at launch is not a valuation of that problem.** It is the Israeli-cyber
  playbook priced on pedigree — Meta/Snowflake/Claroty/Wiz — pattern-matching to the
  Wiz outcome before a single customer number is public.
- **The category is the hard part.** Endpoint is the most consolidated, most
  incumbent-dominated segment in security. CrowdStrike and Microsoft Defender can
  ship "AI app control" as a feature to an installed base of millions of seats. New
  endpoint agents also have to win a deployment fight against agents already installed.
- **Verdict:** ✅ **Real and rising problem, ⚠️ likely a feature-vs-platform fight,
  and the valuation is buying founders rather than validated pain.**

### 6. Pilot Protocol — $4.5M for "the internet for agents"

**What's new:** Out of stealth July 27 with **$4.5M** led by **Version One Ventures**
(Precursor, Night Capital, plus angels Lenny Rachitsky and Ben Tossell). A "network
OS" giving every agent an address so agents can **discover, trust and transact with
each other** without a human wiring the integration. Adoption is a one-line install.

**Deep dive — is it the true problem?**
- **The observation is correct:** today's agents are islands — one owner, one
  machine, no native way to find or trust a peer. If autonomous agent-to-agent
  commerce happens, something like this must exist.
- **Three reasons to be skeptical, in order of severity:**
  1. **The demand is postulated, not observed.** There is very little real
     agent-to-agent transacting today. This is infrastructure for a future that
     hasn't arrived — and "too early" kills more infra startups than "wrong."
  2. **Protocol layers rarely accrue value to startups.** TCP/IP, HTTP, OAuth, and
     more recently MCP and A2A all ended up as standards captured by consortia or
     incumbents. Value pooled *above* the protocol, in applications and platforms.
  3. **The incumbents are already here.** Anthropic (MCP) and Google (A2A) are
     pushing agent interop specs with the distribution to make them default.
- **Verdict:** ⚠️ **Genuinely true *future* problem; probably the wrong layer to
  capture it and probably too early.** The $4.5M seed size is, to be fair, priced
  appropriately for that — this is a correctly-sized bet on an uncertain thesis,
  which is more than can be said for some entries above.

---

## 🇨🇳 China

### 1. Moonshot AI — **Kimi K3** lands, then a Hong Kong IPO in six months

**What's new:** Moonshot released **Kimi K3** on **July 16, 2026** — a **2.8-trillion
parameter** sparse MoE model (104B active per token, 16 of 896 routed experts, 1M
token context, native multimodal), roughly triple K2.6. It debuted **#3 on the
Artificial Analysis leaderboard** (behind Anthropic's Claude Fable 5 and OpenAI's
GPT-5.6 Sol), scoring **57 on the Intelligence Index — the top open-weight result** —
and led Arena's blind front-end coding evaluation. **Open weights shipped July 26–27**
(96 shards, ~1.56 TB on Hugging Face). API pricing: **$3.00/M input, $15.00/M output,
$0.30 cached input**. Moonshot is now finalizing a round at **>$30B** and targeting a
**Hong Kong listing within six months**.

**Deep dive — is it the true problem?**
The stated problem is "build a frontier model." That is real but crowded and not
what's actually being solved here. Look at the three details together:

1. Open weights at near-frontier quality,
2. A **custom "Kimi K3 License" — deliberately not MIT**,
3. Aggressive API pricing against closed-lab margins.

That combination isn't ideological openness; it's **distribution strategy under
export controls**. Moonshot cannot sell compute or cloud into the West. Releasing
weights makes Chinese models the default *substrate* other people build on — the
one distribution channel sanctions don't block — while the custom license retains
strategic control over who gets to do what with them. The true problem being solved
is **"how does a Chinese lab acquire global distribution when it is locked out of
the infrastructure layer?"** and open weights is a sharp answer.

**Verdict:** ✅ **The real problem is distribution, not model quality — and it's
being solved well.** The pricing pressure on closed labs' margins is the second-order
effect worth watching.

### 2. DeepSeek — $7.4B raised, >$50B valuation, STAR-market IPO targeted for 2027

**What's new:** DeepSeek closed its **first external round in June — $7.4B at over
$50B** — and is aiming to list on **Shanghai's STAR market as early as Q2 2027**.

**Deep dive:** DeepSeek's efficiency thesis — competitive models at a fraction of
training and inference cost — remains, as in the last edition, **the most defensible
single thesis in this entire report**, because brute-force scaling is genuinely
economically unsustainable and cost leadership compounds.

What changed is the *shape of the company*. With state-backed capital and a domestic
listing path, DeepSeek is now a **national champion**, and national champions do not
optimize purely for commercial return. That doesn't invalidate the thesis; it means
the company's objective function now includes strategic goals (domestic chip
adoption, sovereign capability) that can diverge from margin. Judge future decisions
against that, not against a pure-play startup benchmark.

**Verdict:** ✅ **Strongest thesis; ⚠️ increasingly a policy instrument as well as a business.**

### 3. Kling AI (Kuaishou) — $2.8B at $15B pre / **$18B post**

**What's new:** Kuaishou's video-generation arm raised **¥19B (~$2.8B)** from
**Alibaba, Tencent, Baidu** and Abu Dhabi's BlueFive Capital, at **$15B pre-money /
$18B post**. Kuaishou's stake diluted from 100% to ~68%; its shares jumped ~6.9%.

**Deep dive — is it the true problem?** Kling has genuine users and genuine revenue
in a real market — that part is not in question. But two things complicate the read:
- **Video generation is the most commoditizable layer in AI.** Model quality
  advantages last months, and every major lab ships a competitive video model.
  Defensibility has to come from distribution (Kuaishou's user base) rather than model.
- **This is a subsidiary carve-out, and the parent's stock rose on the news.** A
  raise that immediately re-rates the parent is partly **balance-sheet engineering** —
  surfacing value for a unit the market wasn't pricing — not purely a capital need.
  That Alibaba, Tencent *and* Baidu all participated in a rival's subsidiary says
  more about strategic positioning than about Kling's standalone economics.

**Verdict:** ⚠️ **Real business, structurally weak moat, and the round's timing
serves the parent as much as the unit.**

### 4. PsiBot — ~$100M at **$1.48B**, "the brain, not the body"

**What's new:** Beijing's **PsiBot** is closing ~$100M at a **$1.48B valuation led by
Chery Automobile**, becoming **China's 22nd embodied-AI unicorn** (~$300M raised
since 2024). It licenses a **Vision-Language-Action model** and "world models" to any
robot maker, gathers its own data with **bespoke gloves and humanoids**, and is
testing at a large Chinese logistics firm and a major fibre-optic cable maker.

**Deep dive — is it the true problem?**
- **The thesis is right in the abstract:** in embodied AI the durable position is
  probably the software brain, not the hardware body — the Android-vs-handset-maker
  argument. Bodies commoditize; intelligence layers don't.
- **But the business model contradicts the thesis.** Licensing the brain to robot
  makers only works if robot makers stay dependent. The lead investor is **Chery, an
  automaker** — precisely the kind of vertically-integrated manufacturer that
  historically builds its own stack once the technology matters. Android worked
  because Google gave it away and monetized elsewhere; a licensing-fee brain has a
  much weaker grip.
- **Credit where due:** owning data collection (gloves, humanoids) and testing in
  boring real deployments — logistics, cable manufacturing — rather than viral demos
  is the correct, unglamorous approach, and it distinguishes PsiBot from most of the
  cohort.
- **The number that should give pause is "22nd."** Twenty-two embodied-AI unicorns
  in a category whose *aggregate* revenue remains negligible is itself the finding.

**Verdict:** ✅ **Correct thesis, ⚠️ business model in tension with it, in a
category showing clear signs of valuation running ahead of revenue.**

### 5. The IPO rush is itself the story

MiniMax and Z.ai listed in Hong Kong in January. Moonshot targets HK within six
months. DeepSeek targets STAR by Q2 2027. Chinese VC hit **~$30B in Q2 — up 424%
year-over-year** — with AI taking **over 60% of all Asian venture funding (~$26B)**.

**Deep dive:** the reporting is explicit that these labs are racing to list **"while
global attention on them is at its highest point ever."** Read that plainly: the
timing is driven by the *window*, not by the companies' readiness or capital needs.
That is a textbook late-cycle signal.

This is not a claim that these are bad companies — Kimi K3 and DeepSeek's efficiency
work are real technical achievements. It's a claim about what the *timing* reveals:
sophisticated operators who believe current valuations are the best they will see for
a while. When builders optimize for the exit window rather than the product cycle,
they are telling you something about their own forecast.

---

## Bottom line: which "problems" are the true ones?

| Startup | Region | Raised | Stated problem | Is it the *true* problem? |
|---|---|---|---|---|
| **Oak** | 🇺🇸/🇮🇱 | $60M seed | Identity was built for humans; agents aren't | ✅ **Strongest**: present-tense pain, GA with customers at seed |
| **DeepSeek** | 🇨🇳 | $7.4B @ >$50B | Brute-force scaling is unsustainable | ✅ Most defensible thesis; now also a policy instrument |
| **Moonshot / Kimi K3** | 🇨🇳 | ~$30B val. | "Frontier model" → really: distribution under sanctions | ✅ Real problem, sharply solved via open weights |
| **Atoms** | 🇺🇸 | $1.7B | Automate the physical economy | ✅ True problem + owns the data loop; ⚠️ big generalization leap |
| **Glow** | 🇺🇸/🇮🇱 | $180M @ $1.2B | AI on endpoints went 15%→45% in a year | ✅ Real problem, ⚠️ feature-vs-platform; priced on pedigree |
| **Arrakis** | 🇬🇧/🇫🇷 | $38M | AI targets 30% of workers, ROI is in the 70% | ✅ True market, ⚠️ misdiagnosed bottleneck |
| **PsiBot** | 🇨🇳 | ~$100M @ $1.48B | Own the robot brain, not the body | ✅ Right thesis, ⚠️ licensing model undercuts it |
| **Enigma** | 🇮🇱/🇺🇸 | $71M seed | Robots are capable but unusable | ⚠️ Real constraint, contested as *the binding* one |
| **Kling AI** | 🇨🇳 | $2.8B @ $18B | Generative video at scale | ⚠️ Real revenue, weak moat, carve-out timing |
| **Pilot Protocol** | 🇺🇸 | $4.5M seed | Agents can't find or trust each other | ⚠️ True *future* problem, wrong layer, too early |

### Three patterns worth carrying forward

**1. The reliable tell is who owns the data loop.** Every entry here has a plausible
story. What separates them is whether the company **generates its own training data**
or must beg for someone else's. Atoms owns its facilities. PsiBot built gloves.
Enigma put its fleet online for strangers to use. Those three control the loop.
Arrakis must persuade aerospace incumbents to open theirs — same thesis, structurally
weaker position. **Ask "where does the data come from?" before "is the market big?"**

**2. Validated demand beats pedigree, and this month gave a clean comparison.**
Oak raised $60M and is already GA with paying enterprise customers. Glow raised
$180M at $1.2B on Meta/Snowflake/Wiz résumés with no public customer numbers. Both
are credible; only one has evidence. Note that the market paid **3× more** for the
one with less of it.

**3. When the strongest players optimize for the exit window, that's data.**
China's best AI labs are racing to list *because attention is peaking*, by their own
account. Meanwhile 43% of all H1 global startup funding went to two US companies.
Both facts point the same direction: extraordinary concentration at the top, and
operators near the top acting like they expect conditions to tighten. The durable
problems in this list — inference and training economics, agent identity, the
physical economy — will outlast that. Most of the valuations won't.

---

### Sources

**US / Europe**
- [Crunchbase — Global startup investment hit record $510B in H1 2026](https://news.crunchbase.com/venture/global-startup-exits-ipo-ma-soar-ai-q2-h1-2026/)
- [Crunchbase — North American startup funding shattered records in H1 2026](https://news.crunchbase.com/venture/na-startup-funding-ma-shattered-records-ai-q2-2026/)
- [Crunchbase — Week's 10 biggest rounds: physical AI startup Atoms leads](https://news.crunchbase.com/venture/biggest-funding-rounds-physical-ai-fintech-defense-atoms/)
- [TechCrunch — Travis Kalanick's robotics company raises $1.7B, led by a16z](https://techcrunch.com/2026/07/22/travis-kalanicks-robotics-company-raises-1-7b-led-by-a16z/)
- [PYMNTS — Kalanick's Atoms secures $1.7B to build physical AI](https://www.pymnts.com/news/artificial-intelligence/2026/uber-co-founder-kalanicks-atoms-secures-1-7-billion-to-build-physical-ai/)
- [Fortune — Arrakis emerges from stealth with $38M to bring AI to industry](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [TechFundingNews — Arrakis raises $38M from Blossom and Accel](https://techfundingnews.com/arrakis-raises-38m-blossom-accel-ai-agents/)
- [TechCrunch — Enigma raises $71M to make controlling a robot as easy as adjusting the volume](https://techcrunch.com/2026/07/27/enigma-raises-70m-to-make-controlling-a-robot-as-easy-as-adjusting-the-volume/)
- [Index Ventures — Investing in Enigma: a new approach to human-robot interaction](https://www.indexventures.com/perspectives/enigma-emerges-from-stealth-our-investment-in-jj-and-gal/)
- [TechCrunch — Oak steps out of stealth to fix the identity mess AI agents are making worse](https://techcrunch.com/2026/07/15/backed-by-60m-in-funding-oak-steps-out-of-stealth-to-fix-the-identity-mess-that-ai-agents-are-making-worse/)
- [PR Newswire — Oak raises $60M to build the AI-native Identity Operating System](https://www.prnewswire.com/news-releases/oak-raises-60m-in-seed-funding-to-build-the-ai-native-identity-operating-system-302826349.html)
- [SecurityWeek — Endpoint security firm Glow launches with $180M at $1.2B valuation](https://www.securityweek.com/endpoint-security-firm-glow-launches-with-180m-in-funding-at-1-2b-valuation/)
- [Help Net Security — Glow exits stealth with $180M to secure the AI-enabled endpoint](https://www.helpnetsecurity.com/2026/07/22/glow-launches-with-180-million-funding/)
- [Tech Startups — Pilot Protocol emerges from stealth with $4.5M](https://techstartups.com/2026/07/27/pilot-protocol-emerges-from-stealth-with-4-5m-to-build-the-internet-for-ai-agents/)
- [Version One Ventures — Announcing our investment in Pilot](https://versionone.vc/announcing-our-investment-in-pilot-the-internet-for-agents/)

**China**
- [Fortune — Moonshot, DeepSeek, and the great Chinese AI IPO rush](https://fortune.com/2026/07/23/moonshot-deepseek-great-chinese-ai-ipo-rush/)
- [Nikkei Asia — Moonshot AI plans Hong Kong IPO as Kimi K3 shocks Silicon Valley](https://asia.nikkei.com/business/technology/artificial-intelligence/china-s-moonshot-ai-plans-hong-kong-ipo-as-kimi-k3-shocks-silicon-valley)
- [Bloomberg — Moonshot plans IPO in six months after China AI breakthrough](https://www.bloomberg.com/news/articles/2026-07-19/china-s-moonshot-plans-ipo-in-six-months-after-ai-breakthrough)
- [MLQ News — Moonshot releases Kimi K3, a 2.8T-parameter open-weight model](https://mlq.ai/news/moonshot-ai-releases-kimi-k3-a-28-trillion-parameter-open-weight-model-rivaling-top-us-systems/)
- [explainX — Kimi K3 open weights: 2.8T parameters, day-0 hosting](https://explainx.ai/blog/kimi-k3-open-weights-2-8-trillion-parameters-july-2026)
- [Outlook Business — DeepSeek, Moonshot, GigaAI: why China's AI startups are rushing for IPO](https://www.outlookbusiness.com/deeptech/deepseek-moonshot-gigaai-why-chinas-ai-startups-are-rushing-for-ipo)
- [Bloomberg — Alibaba, Tencent join $2.8B funding for Kling AI](https://www.bloomberg.com/news/articles/2026-07-02/china-s-kling-ai-raises-2-billion-to-expand-ai-video-operations)
- [Tech Startups — Kling AI raises $2.8B at $15B valuation](https://techstartups.com/2026/07/03/kling-ai-raises-2-8b-at-15b-valuation-with-backing-from-alibaba-tencent-and-baidu/)
- [Bloomberg — China's PsiBot hits $1.48B valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [TechTimes — Chery bets on PsiBot's VLA platform as China births another embodied AI unicorn](https://www.techtimes.com/articles/321342/20260723/chery-bets-psibots-vla-platform-china-births-another-embodied-ai-unicorn.htm)
- [Crunchbase — China and AI lead Asia's startup funding to multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
