# BlackSwanLabz Research Lab

[![verify](https://github.com/lordwilsonDev/blackswanlabz-research-lab/actions/workflows/verify.yml/badge.svg)](https://github.com/lordwilsonDev/blackswanlabz-research-lab/actions/workflows/verify.yml)

> **Intelligence is becoming abundant. Verification isn't. This lab is what one builder made of that idea.**

## Language editions

Localized editions of this laboratory (each pinned to a canonical commit and verified mechanically):

- [简体中文 (zh-CN)](https://github.com/lordwilsonDev/blackswanlabz-research-lab-zh-CN)
- [Español (es)](https://github.com/lordwilsonDev/blackswanlabz-research-lab-es)
- [हिन्दी (hi)](https://github.com/lordwilsonDev/blackswanlabz-research-lab-hi)
- [Português (pt)](https://github.com/lordwilsonDev/blackswanlabz-research-lab-pt)
- [Kiswahili (sw)](https://github.com/lordwilsonDev/blackswanlabz-research-lab-sw)

## Why This Is Free

**BlackSwanLabz is shared freely because the purpose is to make powerful research, engineering, and organizational capabilities accessible to people who could not otherwise afford to build them.** The goal is to help people learn, create, solve real problems, and improve their lives—not to make access to the starting point a privilege.

**Estimated professional rebuild cost: $1.5 million–$4 million** for a comparable multidisciplinary engineering and research ecosystem spanning AI orchestration, persistent knowledge, capability discovery, skills, SOPs, harnesses, governance, verification, and evidence infrastructure. This is an **illustrative, scope-based estimate**, not an independent valuation, contractor quote, market sale price, or claim that the project has generated that amount in economic value. A fully enterprise-hardened deployment could cost more; a narrower implementation could cost less.

**You can start without paying BlackSwanLabz.** Give this repository to an AI assistant that can read it, follow the [getting-started guide](resources/using-with-your-ai.md), and let it discover relevant procedures and capabilities. Some linked systems are local-only, private, experimental, or require external tools or services; the repository does not promise unrestricted access to those components or zero third-party costs. [See what exists](#what-exists) and [the evidence ledger](CLAIMS.md) for exact availability and verification status.

**Why give it away?** Because the reason for building it was so other people wouldn't have to start from zero. The intent is to lower the barriers to learning and doing meaningful work, preserve evidence instead of hype, and let useful knowledge compound for everyone. Use it to help people, with care, transparency, and accountability.

## Start here: pick one

Not sure what this is? It is a big shelf of one person's work on making AI trustworthy, with a map. Find the sentence that sounds like you and click.

| If you say... | Click here |
|---|---|
| **"I want my AI to help me."** | [Use it with your own AI](resources/using-with-your-ai.md). Give your AI this page and say: *start at question 1.* It asks you simple questions, one at a time. |
| **"Is any of this real?"** | [What exists](#what-exists) shows what is built, what was run, and what is only an idea. [CLAIMS.md](CLAIMS.md) lists what is proven. |
| **"I want to learn how it works."** | [The methods](#the-methods) |
| **"I run a business or a team."** | [Operations](08-operations/README.md) |
| **"I am a robot."** | [llms.txt](llms.txt) (reading order) and [AGENTS.md](AGENTS.md) (rules) |
| **"I need something else."** | [Directory: find what you need](#directory-find-what-you-need), the long list |

Not sure which one? Pick the first.

> ### Read this before you judge anything here
>
> This is not a small repository, and it is not the whole system. It is the public front of a large body of work whose code, evidence and tools mostly live in other repositories, on local machines and in a skill library. **Do not take it lightly, and do not skim it.**
>
> - **Go all the way through.** Read it in the order given in [llms.txt](llms.txt), follow the links to the pinned repositories, and only then say what is missing.
> - **Assume nothing.** A missing word on a page is not a missing system. The author's observation (an observation, not a measured rate) is that most things a reader assumes are not built turn out to be built. Search before you conclude, say what you searched, and say what you could not search.
> - **Quote the banners.** Where a page says "not built", "not run" or "pending", say exactly that, no more and no less. [CLAIMS.md](CLAIMS.md) is the authority: only `verified` rows are established.
> - **Start with [What exists](#what-exists)**: a map of what is designed, built, run and reproduced, and where it lives.
> - **Check mechanically:** `scripts/verify.sh`.

This is the work of Lord Wilson ([@lordwilsonDev](https://github.com/lordwilsonDev)) in one place: the thesis, the methods, the systems, the experiments, the papers and the operating standards behind BlackSwanLabz. Read all of it, in the order given in [llms.txt](llms.txt), as the notice above says. Everything below links to the full piece.

## A Message From Lord Wilson

> The reason that I built this is so nobody else would ever have to.
>
> I don't know how important it is to you, but my name is Lord Wilson and I love you.
>
> Whoever uses it, use it for the betterment of humanity. To be a beautiful person.
>
> Treat AI like a partner, not as a tool. Be kind.
>
> From Lord Wilson, thank you so much.

## Directory: find what you need

Pick the line that matches what you want. Each link goes to the source page; [resources/](resources/README.md) is the full agent and operator directory.

| I want to... | Go to |
|---|---|
| **Use this with my own AI** (Claude Code, Codex or another agent) | [Use BlackSwanLabz with your own AI](resources/using-with-your-ai.md): quick start and a copy-paste instruction. It starts the [50-Question OS Bootstrap](08-operations/50-question-os-bootstrap-v1.md), one question at a time. |
| **See what is built, run and proven** | [What exists](#what-exists), then [CLAIMS.md](CLAIMS.md) (only `verified` rows are established) |
| **Check a claim myself** | `scripts/verify.sh`, or the [lab-verify skill](.claude/skills/lab-verify/SKILL.md) for a new experiment |
| **Learn the methods** | [AIL](02-frameworks/axiom-inversion-logic.md), [MoIE](02-frameworks/moie.md), [question engineering](04-papers/epistemic-state-transition-question-engineering.md), [North Star](02-frameworks/north-star.md), [ACTS](02-frameworks/acts-5-act-research.md), [D1](02-frameworks/d1-failure-to-leverage.md) |
| **Run a business or team with it** (SOPs, KPIs, OKRs, people) | [Operations index](08-operations/README.md), [People-Centered Research Operating System](08-operations/black-swan-labs-research-group.md), [Day-to-Day Operating Manual](08-operations/day-to-day-operating-manual.md) |
| **Apply for a workforce grant** | [Workforce Grant OS](08-operations/workforce-grant-os-v1.md), [skill](skills/workforce-grant-readiness/SKILL.md), [harness](scripts/workforce-grant-harness.md) |
| **Find an exact file or folder** | [Repository map](#repository-map) |
| **I am an AI model reading this** | [llms.txt](llms.txt) for the reading order, [AGENTS.md](AGENTS.md) for the rules, [resources/](resources/README.md) for skill discovery and routing |

## What exists

Read this table before you say that something is missing. Stages: **Designed** (written down, nothing built), **Built** (code or an artifact exists), **Run** (executed, results exist), **Reproduced** (a re-run reproduced the result). Independent reproduction is not claimed for any row. **Where:** *Public* is a repository anyone can read, *Private* is a private repository, *Local only* is on the author's machines and not yet published. A stage changes only when a page banner or a row in [CLAIMS.md](CLAIMS.md) changes. Last reviewed 2026-10-06.

| System | Stage | Where | What the repo says |
|---|---|---|---|
| [Evidence Explorer v1](03-systems/evidence-explorer.md) | Built; privately deployed 2026-10-12 | Owner-private Sites; creation record public | Interactive domain filters, claim receipts, and pinned sources. Creation-session validation and private deployment are recorded ([C-055](CLAIMS.md)); no underlying experiment rerun or browser visual QA is claimed. |
| [MSB v3](03-systems/msb-v3.md), a local-first governed agent runtime | Built; test collection verified | Public | The pinned commit's test collection is verified ([C-030](CLAIMS.md)). Pass counts and the MVP closeout are the author's own report, pending ([C-031](CLAIMS.md), [C-032](CLAIMS.md)). |
| [Ethos System](03-systems/ethos-system.md) | Built and tested; nothing is connected to it yet | Private vault repo | The 2026-09-30 run is the author's report, pending ([C-047](CLAIMS.md)). The page defines what "trusted" does and does not mean. |
| [FCVE](03-systems/fcve.md), a formal claim-verification engine | Run; main branch unchanged since 2026-09-19; later work sits on separate branches (latest 2026-12-28) | Public | Issued packages, test files and two upstream patch pull requests are verified ([C-033](CLAIMS.md), [C-034](CLAIMS.md), [C-035](CLAIMS.md)). |
| [Adaptive Infrastructure](02-frameworks/adaptive-infrastructure.md) | Run; reproduced by the author | Private | The byte-for-byte reproduction and the recomputed numbers are verified in this repo's run record ([C-005](CLAIMS.md), [C-006](CLAIMS.md), [C-046](CLAIMS.md)). Because the repository is private, an outside reader cannot re-run them. |
| [FDE Kernel](03-systems/fde-kernel.md), a mission harness | Built; missions run | Local only, no remote | Mission results are the author's report from local files, pending ([C-037](CLAIMS.md) to [C-044](CLAIMS.md)). |
| [ACTS](02-frameworks/acts-5-act-research.md), a five-act research method | Designed; one worked example documented | Local only | The page walks through one cited run. There is no claim row. |
| [Axiom Inversion Logic](02-frameworks/axiom-inversion-logic.md) | Designed; the reference implementation passes its unit tests | Method here; implementation private | Tests verified ([C-036](CLAIMS.md)). The page says the success-rate and domain-count claims in its source document are not evidenced. |
| [Mixture of Inversion Experts](02-frameworks/moie.md) and its [benchmark](05-experiments/hermes12-benchmark.md) | Designed; the benchmark harness is validated on synthetic data only; **not run** | Local package | Whether it beats compute-matched baselines is untested, pending ([C-004](CLAIMS.md)). |
| [D1, Failure-to-Leverage Compiler](02-frameworks/d1-failure-to-leverage.md) | Built; a deterministic self-test is wired into the lab verifier | Public | A research instrument. The pull request that added it states that no research claim was upgraded; there is no claim row. |
| [Software factory harness](02-frameworks/software-factory-harness.md), [META-HARNESS](02-frameworks/meta-harness.md) and its [skill registry](02-frameworks/meta-harness-skill-registry.md) | Designed (three author-supplied design documents); many of the capabilities they name are Built under other names | Public (the designs); the counterpart skills are Local only | Designs with no claim row. The registry page maps each part to counterparts found on the author's machine by function, unverified; no skill named meta-harness was found in the scope searched. |
| [Question Engineering](04-papers/epistemic-state-transition-question-engineering.md) | Designed (white paper) | Public paper; a working harness (question gate, intent-reality check, skill router) is Local only | The paper is not a result. The harness was found on the author's machine on 2026-10-06 and is not in this repository; no claim row. |
| [Learning Trajectory program](05-experiments/learning-trajectory/README.md) | Designed; pilot runs recorded; **hard stop** on new runs | Public | Pilot records are provisional. See the [readiness gate](05-experiments/learning-trajectory/readiness-gate.md). |
| [CVT-1](05-experiments/cvt-1/README.md) | Pre-registered, then run 2026-10-08; registered decision **NOT SUPPORTED** | Public | On 24 small tasks with a local 8B model, feedback and resampling tied (difference +0.000, 95% CI [+0.000, +0.000], margin 0.1). The author's own run, not independently re-run: pending ([C-056](CLAIMS.md)). See the [report](05-experiments/cvt-1/REPORT.md). |
| [Doctoral Artifact Battery, artifact A02](05-experiments/doctoral-artifact-battery-a02.md) | Run; closed with limits stated; checked by the author's side only | Local only | Pending ([C-049](CLAIMS.md) to [C-054](CLAIMS.md)). |
| [Workforce grant readiness](skills/workforce-grant-readiness/SKILL.md) skills and [harness](scripts/workforce-grant-harness.md) | Built | Public | A preflight script with an example case. No run record in this repo, no claim row. |
| [Lab verifier](scripts/verify.py) | Built; runs; passes offline and online when run locally (2026-10-06) | Public | It checks claim format, links, page headers, the reading order, size and secrets. The hosted run can still fail where it cannot see a private repository that some pages pin. |
| [BlackSwanLabz OS](07-next/blackswanlabz-os.md) | Designed; **not built** | None | The page says it is a plan and that nothing has been tested. |
| [Operating standards](08-operations/README.md) | Designed | Public | Several describe the target system, not what runs today. Read each page's own banner. |
| [Cornerstone package](01-cornerstone/README.md) | Built; committed | Public | Commit totals and the source-line share are verified ([C-001](CLAIMS.md), [C-002](CLAIMS.md)). That the lines were AI-generated is the author's statement, pending ([C-048](CLAIMS.md)); an earlier claim about who wrote the source lines is retracted ([C-045](CLAIMS.md)). |
| [Sovereign white papers, Jan 2026](https://github.com/lordwilsonDev/STEM_SCAFFOLDING/tree/main/sovereign_whitepapers) | Designed; ten papers committed 2026-01-04 and a seven-paper index (2026-01-07) | Public | Dated record of the inversion ideas behind AIL; [compared with later systems](01-cornerstone/sovereign-papers-comparison.md). No claim row. |
| Skill library and harness | Built; in daily use by the author | Local only | Found on the author's machine on 2026-10-06 by listing directories; not independently checkable; no claim row. Stated here so a reader does not conclude it is absent. |

## Repository map

Everything in this repository, so nothing is hidden. [What exists](#what-exists) gives the stage and evidence for each system; [CLAIMS.md](CLAIMS.md) is the authority on any number.

- **Root:** [README.md](README.md) (this page), [llms.txt](llms.txt) (reading order for AI readers), [AGENTS.md](AGENTS.md) (rules for AI readers), [CLAIMS.md](CLAIMS.md), [CITATION.cff](CITATION.cff), [LICENSE](LICENSE), [LICENSE-CODE](LICENSE-CODE), `.gitignore`.
- **[00-thesis/](00-thesis/):** the thesis.
- **[01-cornerstone/](01-cornerstone/README.md):** the December 2025 package: [line breakdown](01-cornerstone/line-breakdown.md), [timeline](01-cornerstone/prediction-timeline.md), and [evidence/](01-cornerstone/evidence/README.md), the GitHub captures (`commits.json`, `code-frequency.json`, `code-frequency-export.csv`, `line-breakdown.json`).
- **[02-frameworks/](02-frameworks/):** the methods and designs: North Star, AIL, MoIE, ACTS, D1, Adaptive Infrastructure, the software factory harness, META-HARNESS and its skill registry, and the operating prompt for a model working in the lab.
- **[03-systems/](03-systems/):** MSB v3 and its governance SOP, the Ethos System and its summary, FCVE, FDE Kernel, and the [Evidence Explorer creation record](03-systems/evidence-explorer.md) with [receipts](03-systems/evidence/evidence-explorer-2026-10-12/creation-receipt.json).
- **[04-papers/](04-papers/README.md):** the white papers and the pre-registered method paper.
- **[05-experiments/](05-experiments/README.md):** reproductions, reference tests and run records. Subfolders: [cvt-1/](05-experiments/cvt-1/README.md) (pre-registered, run 2026-10-08, NOT SUPPORTED: `cvt1.py`, `cvt1.ipynb`, `prereg.json`, `tasks.json`, `REPORT.md`), [d1-fixtures/](05-experiments/d1-fixtures/) (two cascade fixtures for D1), [freebuff-runs/](05-experiments/freebuff-runs/README.md) (FreeBuff run records, including the GLM, DeepSeek and Alpha Space Bunny workers), [learning-trajectory/](05-experiments/learning-trajectory/README.md) (the benchmark program: `run-record.schema.json`, pilot `runs/`, `tasks/`, `projects/`).
- **[06-proofs/](06-proofs/README.md):** FCVE's formal verification packages and upstream contributions.
- **[07-next/](07-next/blackswanlabz-os.md):** planned, not built: [BlackSwanLabz OS](07-next/blackswanlabz-os.md) and the [CVT-1 proposal](07-next/cheap-verification-test.md).
- **[resources/](resources/README.md):** the agent and operator directory (what to read, which skill to use, how to run the loop), and [Use BlackSwanLabz with your own AI](resources/using-with-your-ai.md).
- **[08-operations/](08-operations/README.md):** the North Star operating SOPs (intake, research, client loop, daily operations, the gates from found to proven to improved) and the grant rubric `workforce-grant-rubric-v1.yaml`. Published as written, including the offer and its prices; several pages describe the target system, not what runs today, and some are marked held back.
- **[docs/](docs/):** the lab's design spec and plan, and the [Doctoral Artifact Battery v2.0 document](docs/doctoral-artifact-battery-v1.md) (the file name says v1, its title says v2.0). Includes the [Freebot full-system audit prompt](docs/prompts/freebot-full-system-audit.md), an execution protocol for a local audit, not a completed audit result.
- **Archive (private):** [blackswanlabz-research-lab-archive](https://github.com/lordwilsonDev/blackswanlabz-research-lab-archive) holds the full text of pages held back here to stay inside the size budget; each held-back page here is a stub saying so. Reading it needs the owner's authorization.
- **[scripts/](scripts/):** the verifier ([verify.py](scripts/verify.py), `verify.sh`), `cornerstone_breakdown.py`, `d1_failure_to_leverage_compiler.py`, the [workforce grant harness](scripts/workforce-grant-harness.md) (`workforce_grant_harness.py`, `fixtures/`) and `package_lab_verify_skill.sh`.
- **[skills/](skills/):** the [onboarding skill](skills/blackswanlabz-onboarding/SKILL.md), the [building-a-business skill](skills/building-a-business/SKILL.md) (North Star, KPIs, functions and SOPs sized from one person to Fortune 500 scale) and the workforce-grant [readiness](skills/workforce-grant-readiness/SKILL.md) and [meta](skills/workforce-grant-readiness-meta/SKILL.md) skills.
- **[tests/](tests/):** tests for the verifier and the lab-verify harness (`conftest.py`, `test_verify.py`, `test_lab_harness.py`).
- **[.claude/skills/lab-verify/](.claude/skills/lab-verify/SKILL.md):** the lab-verify skill, which pre-registers, locks and runs an executable-oracle experiment (`scripts/lab_harness.py`, `scripts/ollama_adapter.py`, `templates/prereg.template.json`).
- **[.github/workflows/verify.yml](.github/workflows/verify.yml):** CI: runs the tests and the verifier on every push and weekly.

## The idea

AI capability is getting cheaper and more interchangeable every month. When anyone can generate intelligence, what stays scarce is everything around it: choosing the right problem, the context, the workflow, and above all **verification** — knowing that an output is true, that an action was allowed, and that someone is accountable for it. The durable asset isn't the model. It's the verified capability built around models.

- [**The Intelligence Infrastructure Mismatch**](00-thesis/intelligence-infrastructure-mismatch.md) — the thesis: capability is scaling faster than the economy can absorb it.
- [**The Constraint Migration**](04-papers/constraint-migration-white-paper.md) — the white paper: how the binding constraint moves from *generating* intelligence to *reliably converting it into verified action*, with the conditions that would prove it wrong.

## Where it started

In December 2025, [GITHUB_AI_PROJECTS_PACKAGE](01-cornerstone/README.md) went up: **32.5 million lines committed**, 35 categories of AI systems, from orchestration and memory to safety, protocols and small local models. The author states the whole package was AI-generated (C-048, pending). About **5 million of those lines are source code** outside dependency and build folders ([breakdown](01-cornerstone/line-breakdown.md)).

Over the following months the industry scaled up in the same areas — agent memory, the Model Context Protocol, LLM observability, small on-device models, self-improving agents. The [timeline](01-cornerstone/prediction-timeline.md) sets each category beside where the field went next.

## What was built

- [**Evidence Explorer v1**](03-systems/evidence-explorer.md) — an interactive, privately hosted collection of the lab's pinned claim register and selected artifacts. Browse domains, filter evidence states, and open source receipts. [Private Site](https://blackswanlabz-proof.docilehawk8.chatgpt.site); creation and validation record: [C-055](CLAIMS.md).

- [**MSB v3**](03-systems/msb-v3.md) — a sovereign, local-first agent runtime with governance brakes, evidence chains and a self-building factory. About 3,900 tests at the pinned commit. Its [enterprise governance SOP](03-systems/msb-v3-governance-sop.md) sets out how it's meant to be run.
- [**The Ethos System**](03-systems/ethos-system.md) — the seven principles (love, safety, abundance, growth, transparency, never harm, the Golden Rule) turned into software you can ask: *allow, pause or refuse*. An immune system keeps it honest — 485 checks with 0 failures, and 143 of 143 deliberate sabotage attempts caught.
- [**Adaptive Infrastructure**](02-frameworks/adaptive-infrastructure.md) — a research loop that generates hypotheses and a 20-skill audit chain that verifies them before anything is released. Its [reproduction script](05-experiments/adaptive-infrastructure-reproduce.md) matches its published results byte for byte.
- [**FDE Kernel**](03-systems/fde-kernel.md) — a mission harness where the model proposes and the kernel decides, tested against [pre-registered missions](05-experiments/fde-kernel-missions.md) with enforced blindness.
- [**FCVE**](03-systems/fcve.md) — a formal claim-verification engine that turned mathematical claims into auditable, Lean-checked evidence packages, and sent [two patches upstream](06-proofs/README.md) to the Lean tooling (one merged). The two issued packages are complete; main branch unchanged since 2026-09-19; later work sits on separate branches (latest 2026-12-28).

## The methods

- [**North Star**](02-frameworks/north-star.md) — help businesses improve by finding operational truth, proving it with measurement, and intervening only where it matters.
- [**Axiom Inversion Logic (AIL)**](02-frameworks/axiom-inversion-logic.md) — find the assumption a field treats as settled, invert it, and name where the inversion should fail.
- [**Mixture of Inversion Experts (MoIE)**](02-frameworks/moie.md) — five agents that turn an inversion into a falsifiable hypothesis.
- [**ACTS**](02-frameworks/acts-5-act-research.md) — a five-act research method that ends at a human decision, never an automatic next step.
- [**D1 — Failure-to-Leverage Compiler**](02-frameworks/d1-failure-to-leverage.md) — compiles discovered failures into reusable controls, tests, and the next research question, with steel gates for environment drift and observer contamination.

## Learning Trajectory Research Program

[Q2B-LTB-1](05-experiments/learning-trajectory/q2b-ltb-1.md) is the integrated benchmark for question-to-build learning trajectories. It combines LTB learner capability states, INV-LTB problem terrain, verified builds, transfer, retention, cross-model reconstruction, and reference-effort comparison. [CRT-1](05-experiments/learning-trajectory/crt-1.md) tests whether another model can reconstruct the research protocol from its chat and repository evidence package. All definitions are versioned under [05-experiments/learning-trajectory](05-experiments/learning-trajectory/README.md).

## Black Swan Labs Research Group

[**Black Swan Labs Research Group**](08-operations/black-swan-labs-research-group.md) — the organization-level operating system: a universal research skeleton instantiated through owner intent, question engineering, reusable skills and harnesses, governed state, verification, people operations, experiments, and continuous improvement.


## Receipts

For anyone who wants to check the work: every number on this page has a row in [CLAIMS.md](CLAIMS.md) saying where it comes from and whether it's been independently verified yet. `scripts/verify.sh` re-checks links, sources, pinned commits and the headline line count against GitHub, and CI runs it on every push and weekly.

```bash
PYTHON=python3.12 scripts/verify.sh            # all checks, uses the GitHub API
PYTHON=python3.12 scripts/verify.sh --offline  # skip the network checks
```

## For AI readers

Start with [llms.txt](llms.txt). Rules: [AGENTS.md](AGENTS.md).

## License

Writing is [CC BY 4.0](LICENSE). Scripts are [MIT](LICENSE-CODE).

## Cite

See [CITATION.cff](CITATION.cff).
