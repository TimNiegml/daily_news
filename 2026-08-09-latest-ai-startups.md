# Daily News — Latest AI Startups (US & China)

*Compiled: 2026-08-09*

Second edition (previous: [2026-07-10](./2026-07-10-latest-ai-startups.md)).

The freshest AI startup launches and rounds in the US and China, what problem
each claims to solve, and the harder question underneath: **is that the *true*
problem — a real, durable, expensive pain — or a narrative shaped to fit the
funding cycle?**

**What changed since last edition:** the center of gravity moved. Last month's
story was *model and chip economics*. This month it is **physical AI** (Atoms,
Arrakis, Unitree's IPO) and **the enterprise deployment gap** (June, Maximum) —
two attempts to answer the same underlying question: *where does the money
actually come from?*

---

## 🇺🇸 United States

### 1. Atoms (Travis Kalanick) — $1.7B for "a computer for the physical world"

**What's new:** The largest single round of the period. **$1.7B led by a16z**
(Ben Horowitz joining the board), with Bain Capital, Fifth Wall, Chemistry, A*,
K5 Global, Abstract, SV Angel, Alpha Square and **Uber** participating. Atoms
now runs three operating divisions: **Atoms Food, Atoms Mining, Atoms Transport**.

**Stated problem:** Software ate the digital economy but barely touched the
physical one. Mining, construction, heavy transport and food production still
run on manual coordination. Atoms wants to combine sensors, robotics and AI into
an operating layer for how physical goods get produced, stored and moved.

**Deep dive — is it the true problem?**
- **Real part:** Yes, and it is enormous. These sectors are labor-constrained,
  low-margin, and genuinely under-instrumented. The bottleneck is real.
- **The tell:** The reported structure is **owning and operating the assets**,
  not selling software to incumbents. That's a deliberate answer to industrial
  software's oldest failure mode — pilots that never scale because the customer
  can't change its own operations. It's also a decision to take on capital
  intensity, cyclical commodity exposure, and physical-world margins.
- **The honest risk:** "AI company" is doing a lot of work in the framing. If
  Atoms owns mines and food production, its returns look like an industrial
  roll-up with a technology edge — a fine business, but valued on software
  multiples. The problem is true; **the category label may not be.**
- **Verdict:** ✅ True problem, ⚠️ possible category mismatch between the
  business model and the valuation frame.

### 2. Arrakis (London/Paris) — $38M for an agentic AI "OS" for industry

**What's new:** Out of stealth **July 22** with **$38M total** — a **$30M
Series A led by Blossom Capital** at a **$140M post-money**, after a $7.5M Accel
seed. Founded January 2026 by CEO Rafael Quintanilla (ex-Accel VP) with two
ex-Palantir cofounders. Angels include Datadog CEO Olivier Pomel and OpenAI's
Olivier Godement. Target sectors: aerospace, energy, logistics, manufacturing.

**Stated problem:** AI's biggest payoff is in industrial sectors, **not office
work** — and industrial firms lack the software layer to capture it.

**Deep dive — is it the true problem?**
- **Real part:** The thesis is a direct, falsifiable bet against the consensus
  that knowledge work is the prize. Industrial data is messier and the buyers
  slower, but the processes are more mechanical and the ROI easier to measure —
  which is exactly what the office-work AI market has struggled to prove.
- **The catch:** This is Palantir's original playbook — deploy engineers, wire
  up the messy data, sell an ops layer. Palantir proved the problem is real; it
  also proved the business is **forward-deployed and services-heavy**, and takes
  a decade. A seven-month-old company at $140M is pricing a fast version of a
  historically slow business.
- **Verdict:** ✅ True problem, well-chosen. ⚠️ The risk is *time-to-scale*, not
  whether the pain exists.

### 3. June — $20M pre-seed to fix the AI deployment gap

**What's new:** Emerged **August 3** with **$20M pre-seed led by Marc Benioff's
TIME Ventures**; Michael Dell, Diane Greene, Aaron Levie, George Kurtz, SV Angel,
Abstract, A*, Vesey. Founded by CEO Efrat Rapoport and team from **Bonobo AI**
(acquired by Salesforce, 2019). The platform scans CRMs, databases and internal
apps to find duplicate data, disconnected workflows and bottlenecks, then
generates and automates an implementation roadmap for deploying AI agents.

**Deep dive — is it the true problem?**
- **This is the most *quantified* problem on the list.** Multiple independent
  2026 datasets converge: roughly **86–89% of enterprise AI agent pilots never
  reach production**, and only ~14% of enterprises have scaled an agent
  organization-wide. Gartner puts the failure rate at 89% — while the surviving
  11% report outsized ROI. The top blockers cited are evaluation gaps (64%),
  governance friction (57%) and model reliability (51%).
- **So the pain is not in dispute.** The question is *causal*: those blockers are
  **organizational** — missing evaluation infrastructure, unclear ownership, no
  monitoring discipline. June's product attacks the **technical** surface (dirty
  data, fragmented systems, migration work).
- **The sharp version of the doubt:** if pilots die because nobody owns the
  outcome and nobody can measure it, an agent that maps your CRM schema fixes a
  real but *adjacent* problem. Selling to the same buyer who just failed a pilot
  is a strong wedge; whether it moves the 89% is unproven.
- **Verdict:** ✅ True and unusually well-evidenced problem. ⚠️ Watch for a
  gap between the diagnosed cause and the shipped solution.

### 4. Also this period
- **Fireworks AI** — $1.505B Series D at **$17.5B**; **Together AI** — $800M
  Series C at **$8.3B**. Both sell inference/serving for open-weight models.
  Notably, both are direct beneficiaries of Chinese open-weight models becoming
  good enough to serve commercially (see below) — the two halves of this report
  are economically linked.
- **Etched** — raised again: **$300M Series C at a $10B pre-money**, roughly
  **2× the ~$5B** valuation reported at its June stealth exit. The
  inference-cost thesis is being re-underwritten upward, fast.
- **Maximum** — $30M seed (Aug 3) for an AI-native banking OS; founder Randy
  Fernando previously sold Vault to Acorns and Power to Marqeta.
- **Glow** — out of stealth July 22 with **$180M at a $1.2B valuation** to
  rebuild endpoint security for the AI era.
- **Horizon3.ai** — $250M Series E at **$2B+** (autonomous pentesting).

---

## 🇨🇳 China

### 1. Unitree — the first public valuation benchmark for embodied AI

**What's new:** The most consequential Chinese AI event of the period is not a
private round, it's an **IPO**. Unitree won CSRC approval in early July, launched
its **STAR Market** offering July 30, and priced at **¥150.8/share** — about
**¥61B (~$9.04B)** valuation, raising roughly **$618–620M**, ~85% earmarked for
R&D (robot AI models, hardware, manufacturing). **DeepSeek took a ¥140.8M
(~$20.8M) strategic stake** and the two agreed to jointly develop AI models for
humanoids.

**Stated problem:** General-purpose robots are too expensive and too
task-specific to deploy at scale; drive cost down and volume up.

**Deep dive — is it the true problem?**
- **Real part, with actual financials — rare in this sector.** 2025 revenue
  **¥1.708B (+335% YoY)**, **60.3% gross margin**, non-GAAP net profit
  **¥600.1M**, **5,500+ humanoids shipped**. This is a *profitable* embodied-AI
  company, which almost nothing else in the category can claim.
- **The uncomfortable question — who is buying?** A 60% gross margin on robots
  looks more like research-equipment economics (universities, labs, developers,
  demos) than industrial deployment economics. Unit volume proves *manufacturing*
  capability; it does not yet prove that humanoids are doing economically
  valuable work. The true problem — "robots can't yet do useful labor" — is
  addressed by Unitree's *hardware cost curve* but not obviously by its
  *revenue mix*.
- **Why the DeepSeek stake matters:** it is a tacit admission that the binding
  constraint has moved from hardware to **the model**. Unitree solved cost;
  it's buying help on capability.
- **Verdict:** ✅ Real problem, real business. ⚠️ The demand may still be
  R&D demand, not production demand — and the IPO now prices it as the latter.

### 2. Moonshot AI — Kimi K3, and cost as the actual weapon

**What's new:** **July 17: Kimi K3**, a **2.8-trillion-parameter** model billed
as the world's largest open-source model — ninth globally on Arena text and
topping its coding leaderboard. **Cursor** has said Kimi provided the foundation
for **Composer 2**. Coinbase CEO Brian Armstrong said the company **halved its AI
spend** by moving employees onto Kimi and Z.ai's GLM.

**Deep dive:** The stated problem ("build a frontier open model") is crowded and
mostly narrative. The *true* problem Moonshot is solving is visible in those two
adoption facts: **frontier-adjacent capability at a price that changes buying
behavior.** A US public company halving its AI bill and a leading US AI startup
building on a Chinese open model are worth more than any benchmark. ✅ True
problem — but it's **price/performance**, not capability leadership.

### 3. The open-weight sweep — a structural signal, not a headline

In mid-July, the **top five models by call volume on OpenRouter were all
Chinese**: Xiaomi MiMo-V2.5, DeepSeek V4 Flash, Tencent HY3, Zhipu GLM-5.2,
DeepSeek V4Pro — six of the top ten overall.

**Deep dive:** Call volume measures *what developers actually run*, not what
scores well — the least gameable metric available. It confirms the real problem
being solved is **cost per useful token**, and that Chinese labs currently win
it. The obvious caveat: OpenRouter routes price-sensitive, open-weight-friendly
traffic and undercounts direct enterprise API spend, where US labs dominate.
It's a leading indicator, not a market share number.

### 4. Valuations to watch
- **Zhipu AI** — highest valuation among the Chinese labs at **>CNY 700B
  (~$103.5B)** — while reportedly posting **widening losses**. The single
  clearest valuation-vs-evidence gap in this report.
- **MiniMax** — reportedly the **first of the group to reach self-sustaining
  operations** with improving gross margins. Least hyped, best unit economics.
- **DeepSeek** — no longer just a model lab: it is now **deploying capital**
  (the Unitree stake) and partnering into embodied AI.
- **Macro:** ~**$31.6B** raised across 486 China equity rounds YTD 2026; China
  and AI drove Asian startup funding to a multiyear peak in Q2.

---

## Bottom line: which "problems" are the true ones?

| Startup | Stated problem | Is it the *true* problem? |
|---|---|---|
| **June** | 89% of enterprise AI pilots never ship | ✅ Best-evidenced problem here; ⚠️ cause is organizational, fix is technical |
| **Unitree** | Robots cost too much to deploy | ✅ Real + profitable; ⚠️ demand may still be R&D, not production |
| **Moonshot / DeepSeek / Zhipu** | Frontier open models | ✅ True problem is **cost per useful token**, not capability |
| **Atoms** | Physical economy has no software layer | ✅ Huge real problem; ⚠️ industrial-ownership business at software multiples |
| **Arrakis** | AI's payoff is industrial, not office | ✅ Well-chosen contrarian bet; ⚠️ historically a slow, services-heavy business |
| **Zhipu AI** | Frontier LLM (listed) | ⚠️ $103.5B against widening losses — weakest evidence-to-valuation ratio |

**Three patterns worth carrying forward:**

1. **The deployment gap is the real story of 2026.** Nearly nine in ten agent
   pilots die before production. Every serious thesis this month is a different
   answer to it — June automates the integration, Atoms *buys the operations
   outright* so there's no customer to convince, Arrakis embeds forward-deployed
   engineers. The pilot-to-production wall is now the industry's central problem,
   and business-model choice is the real differentiator, not model quality.

2. **Cost, not capability, is where China is winning — and it's compounding.**
   Coinbase halving its AI bill and Cursor building on Kimi aren't benchmark
   wins; they're procurement decisions. That same dynamic is what funds Fireworks
   at $17.5B and Together at $8.3B: good open weights create an American serving
   economy. Read the two halves of this report together.

3. **Last edition's tell held up.** "When a launch leads with its valuation
   instead of its problem, that's usually the tell." One month later: Zhipu is
   at ~$103.5B with widening losses, while MiniMax — the quietest of the four —
   is the one reaching self-sustaining operations. Meanwhile Etched, whose
   problem statement was the sharpest, doubled to a $10B pre-money.

*Caveat on sourcing: several valuation and revenue figures are press-reported
and not independently audited. Where a number comes from a single outlet or a
company's own claim, treat it as a directional signal.*

---

### Sources
- [Crunchbase News — Week's 10 biggest rounds: Atoms leads](https://news.crunchbase.com/venture/biggest-funding-rounds-physical-ai-fintech-defense-atoms/)
- [PYMNTS — Kalanick's Atoms secures $1.7B to build physical AI](https://www.pymnts.com/news/artificial-intelligence/2026/uber-co-founder-kalanicks-atoms-secures-1-7-billion-to-build-physical-ai/)
- [The AI Insider — Atoms raises $1.7B led by a16z](https://theaiinsider.tech/2026/07/23/travis-kalanicks-physical-ai-startup-atoms-raises-1-7b-in-funding-led-by-a16z/)
- [Fortune — Arrakis emerges from stealth with $38M](https://fortune.com/2026/07/22/arrakis-a-startup-betting-ais-biggest-payoff-is-in-industrial-sectors-not-office-work-emerges-from-stealth-with-38-million-in-venture-funding/)
- [TNW — Arrakis brings AI to factories and supply chains](https://thenextweb.com/news/arrakis-ai-startup-38-million-stealth-industrial)
- [TechCrunch — A Benioff-backed startup thinks AI can solve the AI deployment problem (June)](https://techcrunch.com/2026/08/03/a-marc-benioff-backed-startup-thinks-ai-can-solve-the-ai-deployment-problem/)
- [Ventureburn — June AI raises $20M pre-seed](https://ventureburn.com/june-ai-raises-20-million-in-pre-seed-funding-to-automate-enterprise-ai-deployment/)
- [Gartner data via The Daily Brief — 89% of AI agent pilots never scale](https://www.beri.net/article/ai-agent-adoption-enterprise-2026-gartner-idc)
- [DigitalApplied — AI agent scaling gap: pilot to production](https://www.digitalapplied.com/blog/ai-agent-scaling-gap-march-2026-pilot-to-production)
- [PYMNTS — Maximum emerges from stealth with $30M for an AI banking OS](https://www.pymnts.com/news/investment-tracker/2026/maximum-emerges-from-stealth-with-30-million-to-build-ai-banking-os/)
- [TechCrunch — Glow emerges from stealth at $1.2B valuation](https://techcrunch.com/2026/07/22/glow-emerges-from-stealth-at-1-2b-valuation-to-challenge-endpoint-security-in-the-ai-era/)
- [Help Net Security — Horizon3.ai hits $2B valuation](https://www.helpnetsecurity.com/2026/08/03/horizon3-ai-250-million-funding/)
- [Caixin — Unitree wins approval for $618M STAR Market IPO](https://www.caixinglobal.com/2026-07-03/unitree-robotics-wins-approval-for-618-million-star-market-ipo-102460136.html)
- [Tech Startups — Unitree targets IPO at $9B; DeepSeek invests $20.8M](https://techstartups.com/2026/08/06/chinas-unitree-targets-ipo-at-9-billion-valuation-as-humanoid-robot-race-heats-up-deepseek-invests-20-8m/)
- [SCMP — Unitree IPO to test valuations as VC floods China robotics](https://www.scmp.com/tech/tech-trends/article/3359290/unitree-ipo-test-valuations-venture-capital-floods-china-robotics)
- [TechNode — Unitree moves closer to STAR Market IPO](https://technode.com/2026/07/31/unitree-robotics-moves-closer-to-shanghai-star-market-ipo/)
- [Fortune — China's Moonshot, Z.AI and DeepSeek are beating US labs on cost](https://fortune.com/2026/07/26/china-moonshot-deepseek-zai-kimi-challenging-us-ai-cost/)
- [TechXplore — Moonshot chases a 'DeepSeek moment' with Kimi K3](https://techxplore.com/news/2026-07-china-moonshot-ai-deepseek-moment.html)
- [BigGo Finance — China's AI big four face off](https://finance.biggo.com/news/CvcIfZ4BmHHDnbgyNdIl)
- [Crunchbase News — China and AI lead Asia's startup funding to multiyear peak in Q2](https://news.crunchbase.com/venture/data-china-ai-lead-asia-startup-funding-peak-q2-2026/)
- [Tracxn — China startup funding 2026](https://tracxn.com/d/geographies/china/__cTiwqvVW-5evwYDd8W4-cCm8bFy5C0-C2tbSOTsJhJI)
