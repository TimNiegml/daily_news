# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-08-07*

The freshest AI startup launches and rounds out of the US and China (roughly
mid-July → early August 2026), with the stated problem for each — and then the
harder question: **is that the *true* problem, or a narrative shaped for the
funding cycle?**

**Headline of the month:** in both countries, the biggest new money stopped
going to chatbots. It went to *physical* AI — robots, factories, world models.
But the two countries are making that bet in structurally different ways.

---

## 🇺🇸 United States

### 1. Atoms (Travis Kalanick) — $1.7B led by a16z

**What's new:** Uber co-founder Travis Kalanick's physical-AI company **Atoms**
raised **$1.7B** in a round led by **Andreessen Horowitz** (announced ~July 22,
2026). Ben Horowitz joins the board; Uber also participated. Largest round of
the week, and one of the largest early rounds ever for a robotics company.

**Stated problem:** Software ate the digital economy but never reached the
"atoms-based" industries — **mining, construction, heavy transport, food
production**. Atoms wants to be an OEM building the AI + sensors + hardware
stack that automates them. Notably, Horowitz framed the bet **against
humanoids**: specialized robots are "far better suited to most of those jobs."

**Deep dive — is it the true problem?**
- **Real part:** Yes, genuinely. Heavy industry is under-digitized, structurally
  labor-short, and largely untouched by the LLM boom. The **anti-humanoid call is
  the most defensible thing in the whole announcement** — humanoids optimize for
  demo virality; a purpose-built machine wins on cost-per-task in a fixed
  environment. That's a real engineering opinion, not a slogan.
- **The catch:** "Software can't reach atoms" is a *thirty-year-old* thesis, and
  its graveyard is crowded (Rethink Robotics, Zume, most of ag-tech 1.0). At
  announcement there is **no named product, no named customer, no disclosed
  revenue** — $1.7B is being priced on a founder and a TAM sentence.
- **What's actually being bought:** This isn't a technology bet, it's a **capital
  and operations bet** — can you buy your way into fragmented, unionized,
  regulated, capex-heavy industries fast enough to matter? That happens to be
  the exact thing Kalanick is historically good at, which is probably the real
  underwriting logic. But it means the risk isn't "the AI won't work," it's
  "the sales cycle is seven years long."
- **Verdict:** ✅ True problem, ❓ unvalidated at this price. Judge it in 18
  months by named deployments, not by model releases.

### 2. Glow — endpoint security for the AI era ($180M Series A, $1.2B)

**What's new:** Founded 2025, out of stealth **July 22, 2026** as an instant
unicorn: **$180M all-equity Series A at $1.2B** (Sequoia, Cyberstarts, Greenoaks,
Redpoint; Index, Lux, Swish, Operator Collective also in). Team is unusually
senior: CEO **Roi Tiger** (ex-Meta VP Engineering), CTO **Omer Singer** (ex-head
of cybersecurity strategy, Snowflake), VP R&D **Ophir Arie** (ex-Claroty), plus
**Emily Heath** (ex-CISO United Airlines/DocuSign, Wiz board) as CSO.

**Stated problem:** **AI tool usage on corporate devices went from 15% to 45% in
one year.** The endpoint is now where AI enters the enterprise — employees
install tools and wire up agents faster than security teams can review them.
Glow's agents map the environment, score risk live, and auto-enforce what's
allowed to run.

**Deep dive — is it the true problem?**
- **Real part:** This is the **sharpest evidence-to-narrative ratio in the
  batch.** The problem is stated as a *measured delta* (15% → 45%), not a vibe.
  Shadow-AI on endpoints is a concrete, dated, CISO-desk problem right now, and
  agents that install software and spend money make it materially worse than
  classic shadow IT.
- **The catch:** Endpoint is the **most consolidated market in security** —
  CrowdStrike, Microsoft Defender, SentinelOne. "Detect and govern AI tools on
  the device" is precisely the shape of thing an incumbent ships as a *feature
  in a quarterly release*, bundled free. The question isn't whether the problem
  is real; it's whether it's a **company or a module.**
- **What's actually being bought:** At $1.2B pre-revenue, the priced asset is the
  team and its CISO distribution — a Wiz-style "we can sell into the Fortune 500
  on day one" bet. That's a legitimate thesis, but it's a **go-to-market**
  valuation, not a technology one.
- **Verdict:** ✅ Truest *near-term* problem on the list, ⚠️ contested moat.

### 3. Arrakis — agentic AI "OS" for industry ($38M, 7 months old)

**What's new:** London/Paris, ~7 months old, out of stealth July 22, 2026 with
**$38M total** — a **$30M Series A led by Blossom Capital** (Accel, GFC,
MainObject, Rerail) on top of a $7.5M Accel seed. Angels include Datadog CEO
Olivier Pomel and OpenAI's head of business products Olivier Godement.

**Stated problem:** AI spend has concentrated on knowledge work, but the bigger
ROI sits in **aerospace, energy, logistics, manufacturing**. Arrakis deploys
**forward-deployed AI engineers** on-site and stays **model-agnostic** (start on
OpenAI/Anthropic, migrate workloads to open weights as they mature).

**Deep dive — is it the true problem?**
- **Real part:** Best evidence-per-dollar-raised here. **Five paying customers
  including NYSE-listed enterprises**, and a *quantified* outcome — one client
  cut procurement cycle time by **90%**. That's a customer result, not a
  benchmark score. Model-agnosticism is also genuinely correct: in industry the
  model is a commodity input, the workflow integration is the product.
- **The catch:** "Forward-deployed engineers" is the tell. That is **services
  revenue wearing a software multiple.** The real question is not "is industrial
  AI real" (it plainly is) but **"does this productize, or does it stay a
  high-margin consultancy?"** Palantir is the bull case — and also the proof
  that the transition takes on the order of a decade.
- **Verdict:** ✅ True problem, well-evidenced; ⚠️ the risk is business-model
  gravity, not demand.

### 4. Meshy — $400M Series B at $1.5B (AI 3D)

**What's new:** ~**$400M Series B at a $1.5B valuation** (announced July 21,
2026) — the largest round to date in AI 3D, and Meshy's first disclosed
valuation. Founded by MIT PhD **Ethan Hu**. Traction: **12M+ registered users,
100M+ models generated, ARR growing ~12x YoY.** Worth noting: the investor
syndicate is reported to be entirely China-headquartered or China-focused — a
cross-border structure that is increasingly rare.

**Deep dive:** The **most verified problem in this entire edition.** 3D asset
creation is a real, narrow, expensive bottleneck for games, e-commerce and AR,
and 12x ARR growth against 12M users is *demand*, not narrative. No deep-dive
skepticism needed on whether the pain exists. The genuine risk is **absorption**:
3D generation is a capability, and capabilities get swallowed by frontier
multimodal labs. Meshy's defense has to be workflow lock-in and asset libraries,
not model quality.

---

## 🇨🇳 China

### 1. The "world model" gold rush — the story of the quarter

**What's new:** Per IT Juzi's tracking, **23 new world-model startups were
founded in China in the first 7 months of 2026** — more than all of 2025 (20)
and 2024 (10) combined. **18 of the 23 closed their first (or first two) rounds
within months of incorporation**; two were labeled unicorns at *seed or pre-A*.
Sector funding reportedly exceeded **¥10B in a single quarter.** July alone:
Yiseng Brain (seed, Jul 24), Quantum Power (>¥100M seed, Jul 31), PoKe Robot
(pre-A). Liqing Intelligent, founded April 2026, closed a nine-figure-RMB seed
**within two months of existing** (Shunwei, Sequoia China, Hillhouse).

**Bellwether — Manifold AI (流形空间):** founded ~May 2025, **six rounds and
~¥1B (~$148M) raised in barely a year**, now a unicorn. Co-founded with
Tsinghua's FIB Lab; shipped **WorldScape**, a real-time world model claiming
**#1 on the WorldScore leaderboard with ~10% fewer parameters** than
competitors. Newest backers include state-backed CRHC Fund, InnoVen Capital,
BAIC Capital.

**Stated problem:** LLMs learned language; they never learned **physics,
causality, or consequence**. A machine that has to act in the real world needs
an internal simulator of it. Hence world models as the foundation layer for
robotics, autonomous driving, and industrial automation.

**Deep dive — is it the true problem?** This one splits harder than anything
else on the list:

- **The idea is arguably the *most* true problem in this edition.** Pretraining
  a model on physical dynamics rather than text is a legitimate, unsolved,
  foundational research direction. If embodied AI works, something like this is
  why.
- **The execution is the *least* true thing in this edition.** Chinese domestic
  reporting is unusually blunt about it: roughly **100 companies now claim to
  "do world models," but by a strict pretraining standard only 3–5 actually
  are.** Most are prior projects **relabeled** to catch the funding wave.
- **The valuation mechanic is the real story.** Early rounds are reportedly
  priced off *founder pedigree* — top-university researchers and big-lab alumni
  — with the first two rounds paying little attention to technical route.
  Entry valuations start around **¥1.5B**, and the distribution is
  **barbelled with no middle**: you are either a pedigree unicorn or unfundable.
  Announced round sizes are also widely reported to exceed actual amounts.
- **The loop to watch:** *raise big → buy GPUs and hire → top a leaderboard →
  raise bigger.* Every step of that is legible to investors and **none of it is
  a customer.** WorldScore rank is a proxy metric, not revenue.
- **Timeline reality check:** Chinese analysts place world models at roughly the
  **GPT-1/GPT-2 stage (2018–19)** and put meaningful commercialization **5–10
  years out** — against seed valuations already priced like a product exists.
  Known open problems: physical-realism hallucination, missing training data, no
  converged tech stack.
- **Verdict:** ✅ **Real, deep, important problem** — ❌ **currently the clearest
  bubble on this page.** The honest framing: 3–5 of these 23 companies are doing
  the actual work, and today's pricing does not distinguish them from the other
  18.

### 2. Psibot — the 22nd Chinese embodied-AI unicorn *of 2026*

**What's new:** Beijing-based **Psibot** closed ~**$100M at a ~$1.48B
valuation**, led by **Chery Automobile** (~July 23, 2026) — by one count at
least the **22nd Chinese embodied-AI company to cross unicorn status in 2026
alone.** It licenses its **Vision-Language-Action (VLA) model to any robot
maker**.

**Deep dive:** The stated problem is real and well-chosen: **every robot maker
needs a brain, and almost none can build one.** Selling the brain instead of the
robot is the "Android of robotics" play, and it's the right shape of business —
software margins, hardware-partner distribution. Two hard caveats: (1) the
history of neutral-layer plays in hardware is brutal — OEMs habitually
in-source the brain the moment it becomes strategic; (2) taking the lead check
from **Chery, an automaker**, simultaneously validates the tech and
**compromises the neutrality** that makes "license to anyone" work. Watch
whether non-Chery OEMs sign.

### 3. Sector context (the number that matters)

- China's embodied-AI sector reportedly raised **$15.5B+ in H1 2026**, adding
  ~19 unicorns.
- China produced **15 of the world's 23 new robotics unicorns in 2026** — nearly
  two-thirds — overtaking the US in robotics startup formation.
- Robotics venture funding hit a record **$5.6B across 176 deals** through
  mid-May.
- Domestic insiders are openly calling 2026 the **watershed into an "elimination
  round"** — the phrase used is a shift *from fundraising feast to brutal
  consolidation* if commercialization underdelivers.

---

## Bottom line: which problems are the true ones?

| Startup | Stated problem | Is it the *true* problem? |
|---|---|---|
| **Meshy** (US/cross-border) | 3D asset creation is a bottleneck | ✅✅ Verified by revenue — 12x ARR, 12M users. Risk is absorption, not demand |
| **Glow** (US) | AI is entering the enterprise via the endpoint, faster than security can review | ✅ Sharpest evidence (15%→45%), ⚠️ may be a feature, not a company |
| **Arrakis** (UK/FR) | AI's ROI is in industry, not the office | ✅ 5 paying customers, 90% cycle-time cut; ⚠️ services-vs-software gravity |
| **Atoms** (US) | Software never reached mining/construction/food | ✅ Real & old; ❓ $1.7B priced on a founder, zero named customers |
| **Psibot** (CN) | Every robot needs a brain; few can build one | ✅ Right shape; ⚠️ OEM lead investor undercuts the neutral-layer thesis |
| **China world models** (23 cos.) | AI can't act physically without modeling physics | ✅ Deepest problem here; ❌ ~100 claim it, **3–5 actually do it** |

### Three patterns worth keeping

**1. The money moved from tokens to atoms.** The largest new bets in both
countries this window — Atoms ($1.7B), the world-model wave (¥10B+/quarter),
Psibot, Arrakis — are all about acting in the physical world. Nobody's headline
round this month was a chatbot.

**2. The US and China are making the *same* bet with opposite structures.**
The US concentrated ~$1.7B into **one** founder's physical-AI vision. China
spread comparable money across **23 companies chasing one concept.** These fail
differently: the US risks a single very expensive wrong answer; China risks a
**correlated wipeout** where the 3–5 real teams survive and the pricing of the
other 18 unwinds at once. Neither structure is obviously smarter — but only one
of them produces 18 down rounds simultaneously.

**3. The reliable tell, again.** Every genuinely validated problem in this
edition led with a **customer number** — 12M users, 12x ARR, five paying
enterprises, a 90% cycle-time cut. Every speculative one led with a
**valuation, a pedigree, or a leaderboard rank.** Last month's edition ended on
the same note and it held: *when a launch leads with its valuation instead of
its problem, that's the tell.* This month adds a corollary — **a leaderboard
rank is a valuation in disguise, not a customer.**

---

### Sources
- [StartupHub.ai — Kalanick secures $1.7B for Atoms](https://www.startuphub.ai/ai-news/investors-news/2026/kalanick-secures-1-7b-for-atoms)
- [PYMNTS — Uber co-founder Kalanick's Atoms secures $1.7B to build physical AI](https://www.pymnts.com/news/artificial-intelligence/2026/uber-co-founder-kalanicks-atoms-secures-1-7-billion-to-build-physical-ai/)
- [The Next Web — Kalanick raises $1.7B for Atoms, and Uber invests too](https://thenextweb.com/news/travis-kalanick-atoms-1-7-billion-industrial-ai-a16z-uber)
- [SecurityWeek — Endpoint security firm Glow launches with $180M at $1.2B](https://www.securityweek.com/endpoint-security-firm-glow-launches-with-180m-in-funding-at-1-2b-valuation/)
- [SiliconANGLE — AI-native endpoint security startup Glow born a unicorn](https://siliconangle.com/2026/07/22/ai-native-endpoint-security-startup-glow-born-unicorn-raising-180m/)
- [Cybersecurity Tribe — Glow emerges from stealth with $180M](https://www.cybersecuritytribe.com/cyber-security-announcements/glow-emerges-from-stealth-with-180-million-to-reinvent-endpoint-security-in-the-ai-era)
- [The Next Web — Arrakis emerges from stealth with $38M for factories and supply chains](https://thenextweb.com/news/arrakis-ai-startup-38-million-stealth-industrial)
- [Dealroom — Arrakis exits stealth with $38M to bring agentic AI to industry](https://app.dealroom.co/news/note/arrakis-exits-stealth-with-38m-to-bring-agentic-ai-to-industry)
- [PR Newswire — Meshy raises nearly $400M at a $1.5B valuation](https://www.prnewswire.com/news-releases/meshy-raises-nearly-400-million-at-a-1-5-billion-valuation-the-largest-round-to-date-in-ai-3d-302828384.html)
- [TechFundingNews — From MIT research to $1.5B unicorn: Meshy raises $400M](https://techfundingnews.com/from-mit-research-to-1-5b-unicorn-ethan-hus-meshy-raises-400m-for-ai-powered-3d-creation/)
- [KuCoin — 23 new world model startups emerge in China in 7 months](https://www.kucoin.com/news/flash/23-new-world-model-startups-emerge-in-china-in-7-months-2026-sees-rapid-growth)
- [虎嗅 — 2026年世界模型赛道融资超百亿，但真正做预训练的公司仅3-5家](https://www.huxiu.com/article/4880106.html)
- [虎嗅 — 中国世界模型领域三个月融资超百亿，技术路线与商业化挑战并存](https://www.huxiu.com/article/4873721.html)
- [Caixin Global — Manifold AI raises fresh funding as investors bet on 'world models'](https://www.caixinglobal.com/2026-06-18/chinese-startup-manifold-ai-raises-fresh-funding-as-investors-bet-on-world-models-102455541.html)
- [KuCoin — Manifold AI secures $100M, launches real-time world model](https://www.kucoin.com/news/flash/manifold-ai-secures-100m-in-funding-launches-real-time-world-model-with-10-fewer-parameters)
- [36Kr — Sorted out: all world model companies in China](https://eu.36kr.com/en/p/3864199326815239)
- [TechTimes — Chery bets on Psibot's VLA platform as China births another embodied AI unicorn](https://www.techtimes.com/articles/321342/20260723/chery-bets-psibots-vla-platform-china-births-another-embodied-ai-unicorn.htm)
- [Crunchbase News — Embodied AI fuels record robotics funding in China](https://news.crunchbase.com/robotics/embodied-ai-fuels-record-funding-china-ipo-momentum-builds/)
- [Business Today — China overtakes US in robotics race with 15 new unicorns in 2026](https://www.businesstoday.in/world/story/china-overtakes-us-in-robotics-race-with-15-new-unicorn-startups-in-2026-546373-2026-07-31)
- [ChinaBizInsider — 15 embodied AI unicorns in 6 months: China's robot race hits a reality check](https://chinabizinsider.com/15-embodied-ai-unicorns-in-6-months-chinas-robot-race-hits-a-reality-check/)
- [Crunchbase News — The week's 10 biggest funding rounds: physical AI startup Atoms leads](https://news.crunchbase.com/venture/biggest-funding-rounds-physical-ai-fintech-defense-atoms/)
