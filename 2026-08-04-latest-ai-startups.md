# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-08-04*

The July 2026 cohort has a clear centre of gravity, and it is **not** another
chatbot. Capital moved decisively toward **physical AI** (robots, factories,
mines, food) and toward the **plumbing that autonomous agents break** (endpoint
security, industrial data). In China, the story is a frontier open-weight model
that finally moved a valuation — and an embodied-AI unicorn factory running at a
pace that deserves scrutiny.

As always: what problem does each claim to solve, and **is that the *true*
problem** — the durable one — or a story shaped to fit the funding cycle?

---

## 🇺🇸 / 🇪🇺 United States & West

### 1. Atoms (Travis Kalanick) — $1.7B for "atoms-based computers"

**What's new:** On **July 22, 2026**, Kalanick's physical-automation company
**Atoms** closed a **$1.7B equity round led by a16z** (Bain Capital, Fifth Wall,
Chemistry, A*, K5 Global, Abstract, SV Angel, Alpha Square — and **Uber itself**
as an investor). It was the largest single round of the week. Atoms operates
three divisions: **Atoms Food, Atoms Mining, Atoms Transport**.

**Stated problem:** Software has automated the digital economy but stopped at the
loading dock. Atoms wants to build the AI, hardware, and robotics to automate
"the parts of civilization that software can't reach" — making, moving, and
storing physical materials. Kalanick's framing: an OEM building *atoms-based
computers*, the way Uber digitized transport and CloudKitchens digitized kitchens.

**Deep dive — is it the true problem?**
- **Real part:** The gap is genuine and enormous. Mining, food production, and
  freight are enormous cost pools that have absorbed almost none of the last
  decade's AI gains. Labor scarcity in these sectors is structural, not cyclical.
- **The catch:** "Automate food *and* mining *and* transport" is three capital-
  intensive hardware businesses, not one. Each has different physics, different
  regulators, different buyers, and different failure modes. The $1.7B is not
  really buying a *product* — it's buying the right to attempt three moonshots at
  once, on the strength of a founder track record. Uber's own economics took a
  decade and enormous subsidy to resolve; heavy industry does not offer the same
  network-effect escape hatch.
- **Verdict:** ✅ The problem is true and durable. ⚠️ The *scope* is the
  speculative part. Watch whether one division ships revenue before the other two
  consume the balance sheet — that's the real signal, not the round size.

### 2. Glow — securing the endpoint against your *own* AI agents

**What's new:** Emerged from stealth **July 22, 2026** with **$180M at a $1.2B
valuation** (Sequoia, Index, Cyberstarts, Greenoaks, Redpoint). Tel Aviv–based,
founded 2025 by **Roi Tiger** (ex-Meta VP Engineering), CTO **Omer Singer**
(ex-Snowflake head of cybersecurity strategy), and **Ophir Arie** (ex-Claroty).

**Stated problem:** Endpoint security was architected for a world where a *human*
clicks things. Enterprises have since pushed AI agents, coding copilots, and
autonomous dev tools onto corporate laptops — Glow cites AI use on corporate
devices rising **from 15% to 45% in a single year**. CrowdStrike and SentinelOne
were never built to see a non-human actor taking authorized-looking actions. Glow
runs its own agents (on Anthropic and Gemini models via Bedrock, plus an in-house
reasoning layer) to map the environment, score risk live, and enforce policy.

**Deep dive — is it the true problem?**
- **Real part:** This is the strongest *evidenced* thesis in the July cohort. The
  attack surface is new, measurable, and expanding without anyone's permission —
  shadow AI arrives via employees, not procurement. An agent with a developer's
  credentials is indistinguishable from that developer to a signature-based EDR.
  That is a genuine architectural blind spot, not a repositioning exercise.
- **The catch:** "Incumbents can't see it" is the most-attacked claim in security.
  CrowdStrike and SentinelOne have the distribution, the agent already installed
  on the endpoint, and every incentive to ship an AI-activity module — this is a
  **feature-vs-company** race, and Glow's clock is short. A $1.2B Series A prices
  in a category win, not a product win.
- **Verdict:** ✅ Genuinely true problem. ⚠️ The open question is *defensibility*,
  not demand. Also note the pattern: Glow's own product is agents watching agents
   — the AI security market is beginning to sell the cure for its own product.

### 3. Enigma — the most *contrarian* problem statement of the month

**What's new:** Israeli robotics startup, out of stealth **July 27, 2026** with a
**$71M seed** led by **Index Ventures and Ribbit Capital** (Conviction, plus
angels from OpenAI, Anthropic, Thinking Machines, xAI, Cognition). Founded under
a year ago by CEO **Jonathan Jacobi** and CTO **Gal Niv**.

**Stated problem:** Everyone else says robots need better brains. Enigma says the
bottleneck is **the interface** — nobody has made robots *easy to use*. Its pitch
is to make commanding a robot as simple as adjusting a volume dial. It is backing
this with an unusual public experiment: **100+ of its robots put online for
anyone in the world to interact with**, to learn how humans actually want to talk
to machines.

**Deep dive — is it the true problem?**
- **Real part:** Historically credible. Plenty of technology waves were gated by
  interface, not capability — the PC by the GUI, the smartphone by multitouch.
  Industrial robots today still require integrators and weeks of programming per
  task; that friction is real and rarely funded because it isn't glamorous.
- **The catch:** The thesis is only true if robot *capability* is already good
  enough that interface becomes the binding constraint. That is a strong claim in
  2026 — general-purpose manipulation remains unsolved, and if the model is the
  real gap, a beautiful interface on an incapable robot sells nothing. Enigma
  hedges by also building foundation models, which slightly undercuts the purity
  of its own contrarian framing.
- **Verdict:** ⚠️ Right question, possibly one cycle early. The open-robot
  experiment is a genuinely cheap way to find out — and the most intellectually
  honest move in this batch.

### 4. Arrakis — agentic AI for factories, not for the office

**What's new:** London/Paris, founded **January 2026**, out of stealth **July 22**
with **$38M total** ($30M Series A led by Blossom Capital, after a $7.5M Accel
seed; GFC, MainObject, Rerail participating). Angels include **Datadog CEO
Olivier Pomel** and **OpenAI's head of business products Olivier Godement**.
~$140M post-money. Founded by ex-Accel investor **Rafael Quintanilla** with
Haroun Beltaifa, Romain Fouilland, and Mikhail Galkov (Palantir, Revolut,
DeliveryHero, Datadog, ASML alumni).

**Stated problem:** The AI wave has been aimed at knowledge work. Arrakis argues
the bigger payoff is an AI "operating system" for aerospace, energy, logistics,
and manufacturing — where the data is trapped in decades of legacy systems.

**Deep dive — is it the true problem?** The underlying pain is real: industrial
data integration is where AI projects actually die, and Palantir built a large
business on precisely that observation. Arrakis claims **NYSE-listed customers
within six months** — an unusually fast enterprise proof point, and the single
most important thing to verify here. The risk is that this is **services revenue
wearing a software valuation**: heavy per-customer integration work is how
industrial AI historically fails to scale. ✅ True problem, ⚠️ unproven that it
generalizes into a product.

### 5. Also worth noting
- **Ellis AI** (early Aug 2026, **$10M seed** — First Round, Khosla, Thrive,
  645 Ventures, Harlem Capital): AI agents for **private credit managers** buried
  in documents, spreadsheets, and correspondence. Narrow, unglamorous, and
  therefore plausible — the opposite of a platform bet.
- **Oak** (**$60M seed**, Accel/Greylock/CRV co-led): an AI-powered "Identity
  Operating System" — the same agent-identity gap Glow attacks, from the IAM side.
- **Hemispheric** (**$52M** after six years in stealth): a foundation model for
  the human brain.

---

## 🇨🇳 China

### 1. Moonshot AI — the model that actually moved the valuation

**What's new:** On **July 29, 2026**, Moonshot closed **$3.5B at a $35B
valuation**, having targeted only $1–2B; the **National AI Industry Investment
Fund** was among the leads. The catalyst was the **July 16 launch of Kimi K3**,
billed as the first open-weight model in the **3-trillion-parameter class**
(MoE, ~2.8T total parameters, sparse activation). ARR reportedly went **$100M
(March) → $200M (April) → $300M+ (mid-June)**. Moonshot is already sounding out a
further round at a **$50B pre-money**, ahead of a Hong Kong listing later this year.

**Deep dive — is it the true problem?**
- **Real part:** Last month's open question was whether Moonshot could *monetize*.
  Tripling ARR in a quarter is a real answer. And K3 is a substantive technical
  claim, not a benchmark stunt: a sparse 2.8T MoE released **open-weight** is a
  direct assault on the assumption that frontier capability must be a paid API.
- **The catch:** Three things. (a) **$35B on ~$300M ARR is a >100× multiple** —
  priced for a decade of compounding, with a $50B ask already in the air weeks
  later. (b) The **flagship model is free**, so ARR must come from somewhere other
  than the thing driving the valuation — that gap is the whole investment case.
  (c) Open weights carry a **data-governance and jurisdictional concern** for
  Western enterprise buyers that no benchmark score resolves.
- **Verdict:** ✅ The problem — *make frontier AI commercially viable outside the
  US API oligopoly* — is true and is being answered with evidence. ⚠️ The price
  now runs well ahead of the evidence. The velocity of the raise ($35B → $50B ask
  in under a month, pre-IPO) is itself the thing to watch.

### 2. PsiBot (千寻智能) — the 22nd embodied-AI unicorn *this year*

**What's new:** **July 23, 2026** — raising ~**$100M at a $1.48B valuation**, led
by **Chery Automobile**, with **Lens Technology** (Apple/Tesla supplier)
participating. ~$300M raised since founding in 2024, including a ¥2B (~$280M)
angel/Pre-A.

**Stated problem:** PsiBot is a **platform** play, not a robot maker. It licenses
its VLA/"world model" software to any robot OEM, betting the defensible layer in
embodied AI is **the brain, not the body**.

**Deep dive — is it the true problem?**
- **Real part:** The thesis is sound and mirrors the winning pattern in autos and
  phones — hardware commoditizes, the software layer captures margin. Strategic
  investors (an automaker, a precision-components supplier) are the right kind of
  validation: they are potential *customers*, not just financial buyers.
- **The catch:** The context number is alarming. PsiBot is at least the **22nd
  Chinese embodied-AI company to cross $1B in 2026 alone**, and the sector took in
  **~$15.5B in H1 2026 — roughly 5× year-over-year**. Twenty-two unicorns is not
  twenty-two winners; it is a funding regime, and the platform pitch is exactly
  the pitch most of them are making. "We're the brain, they're the body" only pays
  if OEMs decline to build their own brains — and Chery, PsiBot's own lead
  investor, is precisely the kind of company that could.
- **Verdict:** ✅ Right layer of the stack. ⚠️ In a 22-unicorn cohort the thesis
  isn't differentiation — execution and OEM lock-in are, and neither is visible yet.

### 3. AIsphere / PixVerse — 100M users, one-tenth the revenue

**What's new:** **July 14–15, 2026** — Series C extension brought the round to
**¥2.98B (~$439M)**, **led by Alibaba** (with Mirae Asset, BlueFocus, CloudAlpha,
Eastern Bell, iGlobe, LionX and others), pushing valuation **past $2B**. Founded
April 2023 by **Wang Changhu** (ex-MSRA, ex-ByteDance); PixVerse claims **100M+
users across 175+ countries**. In January 2026 it shipped **R1**, pitched as the
first **real-time world model** — video generation as an interactive stream you
can steer, aimed at AI game engines.

**Deep dive — is it the true problem?** The pivot is the interesting part: from
*generating clips* (a crowded, commoditizing race) to *real-time interactive
worlds* (a genuinely harder problem with a clearer buyer in games and
entertainment). That's a company reading its own commoditization correctly. But
the reported gap is the tell — **revenue at roughly one-tenth of its top rival**
despite 100M users. That's a consumer-scale audience with an unsolved monetization
problem, and Alibaba's lead investment looks as much like securing a video-gen
asset in the ecosystem war as underwriting the business. ⚠️ Real technical pivot,
unproven economics.

### 4. Also noting
- **HiDream.ai** (Beijing): **$222M Series C** for its generative-AI platform.
- **Even Realities**: **$150M Pre-Series B**, led by **Meituan**, with Tencent —
  AI hardware/smart glasses.
- Macro: **China + AI drove Asian startup funding to a multi-year peak in Q2 2026**.

---

## Bottom line: which "problems" are the true ones?

| Startup | Region | Stated problem | Is it the *true* problem? |
|---|---|---|---|
| **Glow** | 🇮🇱/🇺🇸 | EDR can't see autonomous agents on the endpoint | ✅ Strongest evidence; ⚠️ feature-vs-company race |
| **Moonshot AI** | 🇨🇳 | Frontier AI must be commercially viable *and* open | ✅ ARR now proves it; ⚠️ 100×+ multiple |
| **Atoms** | 🇺🇸 | Software never reached food, mining, freight | ✅ True & durable; ⚠️ three moonshots at once |
| **PsiBot** | 🇨🇳 | The defensible layer is the brain, not the body | ✅ Right layer; ⚠️ 22 unicorns making the same pitch |
| **Arrakis** | 🇬🇧/🇫🇷 | Industrial data is where AI projects die | ✅ Real pain; ⚠️ may be services in software clothing |
| **Enigma** | 🇮🇱 | The bottleneck is the *interface*, not the model | ⚠️ Right question, likely a cycle early |
| **PixVerse** | 🇨🇳 | Video gen → real-time interactive worlds | ⚠️ Good pivot; 100M users, ~10% of rival's revenue |

**Three patterns worth carrying forward:**

1. **The money left the chat.** July's largest rounds — Atoms ($1.7B), PsiBot,
   Enigma, Arrakis — are all *physical* AI. The consensus has shifted from "who
   builds the best model" to "who gets a model to move something heavy." That is
   a healthier question, and a far more capital-intensive one.
2. **Agents are now a threat surface, not just a product.** Glow and Oak are the
   first wave of companies whose entire market exists because *other* AI products
   shipped. This is the most reliably real demand in the batch: it's created by
   deployments that already happened, not by a forecast.
3. **Last month's tell still holds.** When a launch leads with its valuation
   rather than its problem, discount it. The inverse is also true — the two
   sharpest problem statements this month (Enigma's interface thesis, Ellis AI's
   private-credit paperwork) came attached to the two smallest cheques.

---

### Sources
- [Crunchbase News — Week's 10 biggest rounds: Atoms leads](https://news.crunchbase.com/venture/biggest-funding-rounds-physical-ai-fintech-defense-atoms/)
- [TechCrunch — Travis Kalanick's robotics company raises $1.7B, led by a16z](https://techcrunch.com/2026/07/22/travis-kalanicks-robotics-company-raises-1-7b-led-by-a16z/)
- [PYMNTS — Kalanick's Atoms secures $1.7B to build physical AI](https://www.pymnts.com/news/artificial-intelligence/2026/uber-co-founder-kalanicks-atoms-secures-1-7-billion-to-build-physical-ai/)
- [TechCrunch — Glow emerges from stealth at $1.2B valuation](https://techcrunch.com/2026/07/22/glow-emerges-from-stealth-at-1-2b-valuation-to-challenge-endpoint-security-in-the-ai-era/)
- [SecurityWeek — Glow launches with $180M at $1.2B valuation](https://www.securityweek.com/endpoint-security-firm-glow-launches-with-180m-in-funding-at-1-2b-valuation/)
- [Help Net Security — Glow exits stealth to secure the AI-enabled endpoint](https://www.helpnetsecurity.com/2026/07/22/glow-launches-with-180-million-funding/)
- [TechCrunch — Enigma raises $71M to make controlling a robot as easy as a volume dial](https://techcrunch.com/2026/07/27/enigma-raises-70m-to-make-controlling-a-robot-as-easy-as-adjusting-the-volume/)
- [TechTimes — Enigma's thesis: robot interfaces, not raw AI, are the adoption bottleneck](https://www.techtimes.com/articles/321769/20260728/enigma-raised-71m-thesis-robot-interfaces-not-raw-ai-are-adoption-bottleneck.htm)
- [Fortune — Arrakis emerges from stealth with $38M for industrial AI](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [TNW — Arrakis: $38M to bring AI to factories and supply chains](https://thenextweb.com/news/arrakis-ai-startup-38-million-stealth-industrial)
- [TechCrunch — Ryan Williams raises $10M seed for Ellis AI (private credit)](https://techcrunch.com/2026/07/31/repeat-founder-ryan-williams-raises-10m-seed-for-an-ai-startup-for-private-credit-managers/)
- [SecurityWeek — Oak emerges from stealth with $60M](https://www.securityweek.com/oak-emerges-from-stealth-mode-with-60-million-in-funding/)
- [Bloomberg — Moonshot AI passes funding goal to hit $35B value](https://www.bloomberg.com/news/articles/2026-07-29/china-s-moonshot-ai-passes-funding-goal-to-hit-35-billion-value)
- [TechTimes — Moonshot closes $3.5B, but open weights carry China data risk](https://www.techtimes.com/articles/322091/20260729/moonshot-ai-closes-35b-round-its-open-weights-come-china-data-risk.htm)
- [Bloomberg — China's PsiBot hits $1.48B valuation](https://www.bloomberg.com/news/articles/2026-07-23/china-s-psibot-becomes-latest-ai-startup-to-hit-1-billion-value)
- [TNW — PsiBot hits $1.48B betting on "world models"](https://thenextweb.com/news/psibot-china-world-models-1-48-billion-valuation)
- [TechTimes — Chery bets on PsiBot's VLA platform](https://www.techtimes.com/articles/321342/20260723/chery-bets-psibots-vla-platform-china-births-another-embodied-ai-unicorn.htm)
- [Caixin Global — Alibaba leads $439M round for AIsphere](https://www.caixinglobal.com/2026-07-15/alibaba-leads-439-million-funding-round-for-ai-video-startup-aisphere-102464241.html)
- [TechNode Global — PixVerse raises $439M Series C for real-time interactive worlds](https://technode.global/2026/07/14/ai-video-generation-platform-pixverse-raises-439m-series-c-to-build-real-time-interactive-worlds-game-engine/)
- [BigGo Finance — AIsphere valuation tops $2B, revenue one-tenth of top rival](https://finance.biggo.com/news/e088bc88-ab71-4e9e-a2b8-8a40ab1e474f)
- [Crunchbase News — China and AI lead Asia's startup funding to multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
- [Calcalist CTech — Enigma emerges from stealth with $71M seed](https://www.calcalistech.com/ctechnews/article/h1tdxjhrgx)
