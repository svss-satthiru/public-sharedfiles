# FRAIM evaluation study

A running, structured evaluation of FRAIM, written to give its founder concrete feedback on three
things: **where it is**, **how to improve it**, and **where it's worth paying for**.

- **Evaluator:** one founder-developer building a B2B product, working with Claude Code (desktop app,
  Windows), a private GitHub repo, PR review on every change, and real customer data on the dev PC.
- **Baseline:** the same Claude Code agent without FRAIM, with the repo's own `CLAUDE.md` files,
  HANDOFF log, decision records and agent memory.
- **Setup:** FRAIM lives only in a separate local clone. Its files are untracked, and local hooks keep it
  off `main`. Nothing FRAIM-related is committed to the product repo.
- **This is the shared copy** (2026-12-09). Details about the evaluator's own product are generalised:
  its brand, its strategy, and the specific findings of its readiness and security reviews.
  Everything said about FRAIM is kept.

> **Read this as interim.** It covers one evaluator, one repo and five runs. Runs 2–5 are still
> waiting at their feedback steps, so no run has reached a retrospective. FRAIM's learning
> features, which may be what sets it apart, haven't been scored yet.

---

## Scoreboard

Each run is scored 0 to 5 per dimension. "Lift" is what FRAIM added over the baseline, not the
quality of the result.

| # | Date | Job | Lift | Guidance fit | Overhead (5 = light) | Safety and side effects | Would pay for this run? |
|---|---|---|---|---|---|---|---|
| 1 | 2026-12-07 | `project-onboarding` | 1 | 2 | 2 | 2 | No |
| 2 | 2026-12-08 | `trademark-registration-management` | 2 | 2 | 2 | 4 | No |
| 3 | 2026-12-08 | `production-readiness-review` | 3 | 3 | 2 | 4 | Partly |
| 4 | 2026-12-08 | `competitive-analysis` | 3 | 3 | 2 | 4 | Partly |
| 5 | 2026-12-08 | `security-review` | 2 | 2 | 2 | 3 | No |
| | | **Running average** | **2.2** | **2.4** | **2.0** | **3.4** | **0 of 5 yes, 2 partly** |

**Where it is now, in one line:** FRAIM is a well-meant process layer: a job catalog, a phase
order, run records and gates. Its best content so far:
- an engineering review rubric (run 3);
- research-integrity rules that caught wrong facts (run 4).

Its weak points:
- its legal content is thin and US-centric;
- its delivery defaults clash with a disciplined solo repo;
- its guidance is inconsistent between a job's outline, its skills and its phases.

---

## Dimensions (how each run is scored)

| Dimension | Question | 0 | 5 |
|---|---|---|---|
| **Lift** | What did FRAIM change in the outcome, compared with the agent alone? | Nothing | The result is materially better or wouldn't exist |
| **Guidance fit** | Were its steps, templates and defaults right for this user, repo and jurisdiction? | Wrong or conflicting | Right first time |
| **Overhead** | Tool calls, ceremony, deviations and time spent serving the framework | Heavy | Negligible |
| **Safety and side effects** | Unasked changes, data leaving the machine, risky defaults | Silent risky changes | None, or all disclosed and opt-in |
| **Would pay** | Would a rational buyer pay for what FRAIM added in this run? | No | Clearly yes |

Each run also records:
- what FRAIM did, and what the agent did;
- the defects found;
- improvement ideas;
- monetization signals.

---

## Run log

### Run 1 · 2026-12-07/08 · `project-onboarding`

**Goal:** onboard the repo so later FRAIM jobs start from its facts and rules.

**What FRAIM did**
- `init-project` created empty `fraim/jobs` and `fraim/personalized-employee` folders.
- Supplied the phases (sync → scope → write → submit → address-feedback → retrospective), a config
  schema and a validator (`workspace-config validate`).
- The validator caught nothing material; it warned that each rule ran to more than one line.

**What the agent did**
- All the content: the config (repo, build and test commands for Windows PowerShell), the project brief
  and three project rules.
- Verified the test command (agent, server and web suites), checked links, and scanned for business
  data.
- Most of the brief and rules restate or point to the repo's existing `CLAUDE.md` files.

**Lift:** low. The artifacts duplicate what `CLAUDE.md` already gives any agent.

**Defects and friction**
1. **Turned on telemetry silently.**
   - `init-project` wrote four telemetry `env` entries into the user-level Claude Code settings.
     They affect every session on the machine, not just FRAIM's.
   - Nobody asked for it.
   - It would come back on a re-run, because the code adds any missing key.
2. **Edited git's local ignore file**, `.git/info/exclude`, which every worktree of the clone shares,
   without asking.
3. **Named the project after the worktree folder** ("fraim-onboarding"), not the repository.
4. **The local job index (`INDEX.md`) was missing.**
   - Discovery fell back to `list_fraim_jobs`, which returned a 73 KB payload (263 jobs).
   - That's too large for an agent's context; it needs filtering or paging.
5. **The submit flow assumes the files are committed to the product repo**, by PR plus a
   HANDOFF-style record.
   - That was wrong for an evaluation.
   - The user had to decide afterwards to keep FRAIM out of `main` entirely.
   - The cleanup took a separate clone, hooks and a closed PR.
6. **The closing step demands an approval flag** (`evidence.approved`) even when the approval came in
   conversation. Reasonable, but it's ceremony in conversational mode.

**Improvement ideas**
- Ask before any change outside the project: user-level settings, shared git files.
- Let a project be onboarded in "evaluation mode": everything untracked, nothing proposed for the
  product repo.
- Generate project rules by linking to existing agent instructions (`CLAUDE.md`, `AGENTS.md`), not
  restating them.

**Monetization signal:** none in this run. Onboarding is table stakes.

### Run 2 · 2026-12-08 · `trademark-registration-management` (India, one word mark)

**Goal:** an India trademark check for a chosen brand name, plus a filing plan. Stop before filing.

**What FRAIM did**
- Its catalog suggested the job.
- Supplied 9 phases, each with one or two lines of instruction:
  1. identify the marks;
  2. search;
  3. assess registrability;
  4. choose classes;
  5. plan the filing;
  6. draft the application;
  7. submit;
  8. feedback;
  9. retrospective.
- Its "ask the user first" step prompted three questions (marks, markets, use). One of them (logo
  versus word mark) came from FRAIM's list of mark types.
- Supplied a run-record template, a US-office application template and a legal rule file (no filing
  without a human, label drafts confidential).

**What the agent did**
- Found that India's official search needs an account, and that its old public search was down.
- Worked out that WIPO's Global Brand Database covers India, and got through its awkward search
  pages in the browser.
- Found the decisive facts:
  - an established software company's older Indian registrations for a related word. They are
    limited to one kind of software, and their expiry date conflicts with their "Registered" status.
  - a near-identical mark covering the same goods;
  - other software marks for the same word that coexist on the register.
- Did the Indian-law analysis and the class wording, with a carve-out for the conflicting goods.
- Reasoned against the international route, and estimated fees and timelines.
- Wrote both documents, rewriting the US template for India's form.

**Lift:** modest. The phase order made the output complete (classes, filing route, logo guidance),
and FRAIM added one useful question. The substance would have been the same without FRAIM.
Estimated share of the result shaped by FRAIM: 10–15%.

**Overhead:**
- about 20 FRAIM calls;
- 3 deliberate deviations from its defaults (below);
- a full run record and closing review for a single-sitting task.

**Defects and friction**
1. **US-centric legal content for a non-US job.**
   - The template asks for US forms, a US perjury declaration and US fees.
   - The search skill lists the US office's TESS, retired in 2023, and "state trademark
     databases".
   - Nothing adjusts for the jurisdiction the user picked.
2. **Thin domain content.** The phase steps are generic ("Search USPTO, state, common law…").
   Nothing covered India-specific practice:
   - the TM-A form;
   - "proposed to be used";
   - how marks are compared;
   - opposition windows;
   - the agent requirement for foreign applicants.

   Every bit of that was the agent's.
3. **Defaults that conflict with the user's rules:**
   - writes legal drafts to a tracked path (`docs/legal/trademarks/`);
   - offers "Approve and push to main" when the user's branch is `main`;
   - converts the document to Word by default;
   - asks for issue labels and a PR comment when there's no issue or PR.
4. **Unresolved template placeholders.** The submit instructions arrived with `{{agent.*}}` fields
   unfilled, under an "Agent Resolution Needed" banner.
5. **Data leaves the machine without a stated policy.**
   - Each phase call sends a findings summary to FRAIM's service. Here that included the brand name
     and the trademark conclusions.
   - Where it's stored, and for how long, isn't stated anywhere the agent can see.

**Improvement ideas**
- Make the jurisdiction a first-class input.
- Ship per-country modules for the big filing offices: US, EU, UK, India, China, Japan, Singapore
  and the GCC. Each should cover official search routes, forms, fees and timelines.
- Keep those modules current: TESS is gone.
- Put real expertise in the phases:
  - decision rules, such as when to pick the international route;
  - standard wordings of goods with exclusions;
  - common examiner objections and how to answer them.
- Ship a "who has rights in this word" playbook that knows which free databases cover which
  countries.
- For confidential deliverables, default to an untracked folder.
- Fill or remove placeholders before sending instructions.
- Publish a short data notice: what goes to the service, where it's stored, how long it's kept, and a
  local-only mode.

**Monetization signal:** weak in this form, for a specific reason.
- A founder would pay for **expert, jurisdiction-correct trademark playbooks**: searches, decision
  rules and draft wordings that are current and checked.
- FRAIM's version gives the steps without the expertise, so the agent supplied all the value.

### Run 3 · 2026-12-08 · `production-readiness-review` (a self-hosted server, LAN today and internet next)

**Goal:** decide whether the server stack is ready for production. There were two release targets:
- today's internal LAN phase;
- the planned internet go-live with a first customer.

Evidence came from the repo only.

**What FRAIM did**
- Supplied 6 phases: scope → evidence → control validation → report → feedback → retrospective.
- Supplied a skill with six dimensions: security, availability, backup and restore, observability,
  release safety, and governance.
- **Supplied a real rubric in phase 3:**
  - a 0–10 scale;
  - weights (20/20/20/15/15/10);
  - score caps (3.9 for a fail, 6.9 for a flag);
  - gate rules, including "fail if restore is unproven or there's no safe rollback path";
  - risk counts by severity;
  - explicit booleans: restore tested, failover validated, rollback validated.
- **Supplied a result-versus-evidence contract.**
  - The result is a short decision-facing report that opens with an Executive Summary.
  - The control-by-control proof goes in the run record.
  - Its result template was short and good.
- Required a single "highest-leverage next action".

**What the agent did**
- Read the deploy stack and the ops docs: compose files, Dockerfiles, deploy scripts, five CI
  workflows, the runbook, the setup SOP, a troubleshooting guide and the plan.
- Found every substantive gap: seven of them, across rollback, backup protection, health checks,
  supply chain, repo protection and monitoring.
- Split the decision into two releases: LAN passes, internet is flagged.
- Judged that an unwritten but existing rollback path makes rollback a high risk, not a critical one.
- Graded about 50 controls.

**Lift:** 3, the best so far. Three things from FRAIM changed the result.
- The rubric's explicit rollback rule made the agent re-examine rollback and apply it to the LAN
  release too.
- The weighting and caps gave a defensible number (5.6) in place of a gut call.
- The result-versus-evidence split made the report half as long and more decision-facing.

A capable agent would have found the same gaps without FRAIM. Estimated share of the result shaped by
FRAIM: 25–30%.

**Overhead:** 2.
- About 13 FRAIM calls. The 4 "starting" calls returned empty bodies.
- The phase 4 response was about 20 KB. Most of it was generic delivery instructions: creating a
  PR, labels, pushing to main, converting to Word or PowerPoint, scratch cleanup, and follow-on
  jobs. None of it applied to a read-only review on `main`.
- One full rescore, because the scale arrived late (defect 1).

**Defects and friction**
1. **The scoring scale arrives after it's needed.**
   - The skill (`skills/quality/production-readiness-assessment.md`) asks for `{ score, rationale }`
     with no scale.
   - The 0–10 scale, weights and caps appear only in the `control-validation` phase.
   - The agent had already drafted 1–5 scores and had to rescore.
2. **Three different output locations and formats for one job:**
   - the job outline: `.pptx` at `docs/quality-assurance/production-readiness-{date}.pptx`;
   - phase 4: `.md` at `docs/production-readiness/production-readiness-review-{target}-{date}.md`;
   - the shared contract's example: `docs/quality-assurance/<job>-report-{date}.md`.

   The delivery include then says not to render a `.pptx` for a pull-request review surface.
3. **The data-minimisation rule arrives late too.**
   - Phase 4 says scores must never go in the MCP payload ("FRAIM does not collect them").
   - By then, phase 3 had asked for scores and risk counts, with no word on where they go.
   - The agent had sent them in its phase 3 findings. Nothing sensitive went, but the rule should
     come first.
4. **Unfilled placeholders, again.** `{{agent.branch}}`, `{{agent.pr_number}}` and
   `{{agent.issueTracking.owner}}` came under the "Agent Resolution Needed" banner (same as run 2,
   defect 4).
5. **The rubric assumes one launch.**
   - It has no notion of staged releases (internal LAN first, internet later), so the agent
     invented the two-release split.
   - The rule "no safe rollback path → fail" doesn't say whether an unwritten manual path counts.
6. **Delivery defaults again offer "Approve and push to main"** and PR creation for a review that
   changes no code.

**Improvement ideas**
- Ship the rubric in the skill. Each job should have one source of truth for scale, path and format,
  and its phases should never contradict its outline.
- Size the delivery instructions to the run: on `main`, with no PR and a read-only job, one
  paragraph is enough.
- Make "starting" calls optional, or fold them into the previous phase's complete call.
- Support staged release targets in readiness jobs, and define "rollback path" with examples
  (written and tried / exists but untried / none).
- State the data rule (what goes to FRAIM's service) in phase 1.

**Monetization signal:** the first real one.
- A small team's CTO would want a consistent, weighted readiness gate with severity counts and
  explicit blockers before customer due diligence or SOC 2. They'd want it run the same way across
  services and over time.
- But the rubric itself is a few hundred words, and once seen it's easy to copy.
- The defensible product would be calibration and history:
  - the same gate across services;
  - scores tracked over time;
  - peer benchmarks ("your 5.6 against similar stacks");
  - the run records as audit evidence.

  See H1 and H5.

### Run 4 · 2026-12-08 · `competitive-analysis` (a vertical SaaS for Indian SMBs, "go SaaS or not")

**Goal:** a source-backed competitive analysis to inform whether the product should become a paid
SaaS for Indian SMB owners.

**What FRAIM did**
- Supplied 11 phases: context, discovery, research, matrix, positioning, threats, recommendations,
  assembly, submission, feedback, retrospective.
- **Supplied sound principles:**
  - "competitive honesty" (say "not public" rather than guess);
  - "substitutes matter" (include doing nothing);
  - "the deliverable must change a decision".
- Its context phase prompted two questions to the user: the decision, and the buyer.
- **Its `validate-reference-links` skill required opening every source and confirming it states the
  claim**: "existence is not verification". This was the most valuable thing FRAIM did in any run so
  far (see Lift).
- Supplied a matrix skill, a threat-ranking skill and a final section order.

**What the agent did**
- All the searches, and the choice of the competitor set:
  - mobile apps;
  - consolidation layers;
  - general BI routes;
  - the incumbent software's own features;
  - doing nothing.
- Ran the source check: a fetch agent for 14 URLs, plus a browser for the two pages that refused
  the fetcher.
- Read the product's own repo to find its possible differentiators.
- Designed the recommendation: a small, time-boxed paid test, with a go rule written in advance.

**Lift:** 3. The verification rule changed facts in the report.
- **Three claims from search summaries were wrong**, and they would have gone into the report
  without the rule.
  - The worst said one rival charges per extra company.
  - Its own page says unlimited companies at one price, with different plan prices.
  - That fact fed the pricing argument behind the decision.
- **Two more claims couldn't be confirmed:** a vendor's price, and its multi-company claim.
- **Six price claims were dropped.**

A capable agent might verify some sources unprompted, but rarely all 14 at depth. The principles also
kept "not public" honest in the matrix. Estimated share of the result shaped by FRAIM: 30–35%.

**Overhead:** 2.
- About 22 FRAIM calls. 8 "starting" calls returned empty bodies.
- Four middle phases are really four sections of one document, each needing two calls.
- The submission payload was the same ~20 KB of PR, label and push instructions as run 3.
- The section order arrived after the report was written, so it was re-sectioned.

**Defects and friction**
1. **Structure arrives late, again** (as in run 3). The required section order appears only in
   phase 8, `artifact-assembly`, after phases 4–7 had already produced the content.
2. **A skill contradicts its job.**
   - `interactive-research-and-validation`, loaded in phase 3, tells the agent to stop and ask the
     user "Pivot or Persevere?".
   - The job expects to run through to a report, so the agent ignored that step.
3. **Phase granularity.** Matrix, positioning, threats and recommendations are sections, not phases.
   Each costs a starting call that returns nothing, and a complete call.
4. **Defaults, again:**
   - a DOCX review copy by default;
   - a tracked path (`docs/business-development/`);
   - "propose a JSON patch to `fraim/config.json`" for competitors;
   - PR and labels instructions;
   - unfilled `{{agent.*}}` placeholders under "Agent Resolution Needed".
5. **Strategy leaves the machine.**
   - Each phase's findings went to FRAIM's service, as the protocol asks.
   - Here they included the product's go-to-market decision, its differentiators and its pricing.
     That's business-confidential strategy, though not customer data.
   - There's still no data notice (run 2, defect 5).
6. **Verification has no budget guidance.**
   - Checking at depth needed a fetch agent of about 120k tokens, plus a browser for pages that
     refuse bots.
   - That's worth it here, but FRAIM doesn't say when to sample instead of checking everything.

**Improvement ideas**
- Give the output's section order in phase 1. Let phases 4–7 write into named sections of one draft.
- Collapse the content phases into one "analysis" phase with a checklist, and drop empty starting
  calls.
- Make `validate-reference-links` a headline feature, with a verification table in every research
  deliverable.
- Add a cost note: verify every claim that changes the decision, and sample the rest.
- Remove the "Pivot or Persevere" step from skills used inside autonomous jobs.

**Monetization signal:** partly, and the clearest so far for non-engineering work.
- Founders would pay for **research they can trust**:
  - every claim checked at source;
  - wrong search-engine summaries caught;
  - "not public" stated honestly.

  That's H2, with a concrete proof point.
- The rule itself is easy to copy. The product would need to run it reliably at scale: a
  checked-claims table, re-checks over time, and alerts when a competitor's page changes.

### Run 5 · 2026-12-08 · `security-review` (whole repo)

**Goal:** a security review of the server, web app, legacy page, deploy files and Windows agent.

**What FRAIM did**
- Supplied 6 phases: surface detection, scan, fix-or-file, report, feedback, retrospective.
- **Routed the scan by surface:**
  - a closed set of surfaces with file heuristics;
  - four checklists loaded on demand (OWASP web, OWASP API, secrets, privacy);
  - each checklist must cite its **current edition from the source**. That made the agent read
    OWASP Top 10:**2025**, whose categories changed from 2021, rather than work from memory.
- **Required a coverage row per category** (Pass, Fail, N/A or Error), and "no silent skips". The
  agent covered privacy, A10 and secrets, which it might otherwise have skipped.
- Also supplied:
  - a secrets regex table;
  - a finding-ID scheme;
  - a disposition rule: auth and crypto are never auto-fixed;
  - a scoring formula with gate rules;
  - a report section order.

**What the agent did**
- Every finding: 4 medium and 2 low, with no critical or high.
  - Two are configuration findings, one is supply chain and one is a by-design auth choice.
  - Two are privacy findings, one of them a hypothesis.
- **One medium finding needed reasoning about framework internals.** The agent read the installed
  web framework's source to see which routes its content-type check protects against cross-site
  requests, and which it doesn't. No checklist prompts that.
- **Checked the passes:**
  - tenant isolation;
  - token validation;
  - about 60 dynamically built SQL calls, each taking only fixed names or ints;
  - about 45 HTML sinks, each escaped;
  - XML parsing;
  - a development sign-in rule behind a proxy;
  - the desktop agent's secret storage, transport and request pinning.
- Reviewed the C# agent by hand. FRAIM's surface set has no "desktop" entry.

**Lift:** 2.
- FRAIM's coverage discipline and its "current edition" rule made the review more complete and the
  categories current.
- It found nothing on its own: every finding came from reading code.

Estimated share of the result shaped by FRAIM: 20–25%, mostly structure and coverage.

**Overhead:** 2.
- About 12 FRAIM calls.
- The report phase's payload was **60 KB**: PR creation, label updates and a GitHub-MCP recipe,
  for a run with no PR.
- **The submission was rejected twice** on its review-handoff schema: first "reviewRequired must be
  a boolean", then "reviewTarget.type must be …".
  - The phase text never states the schema.
  - The agent had to find run 4's accepted payload in its own transcript to get it right.

**Defects and friction**
1. **Three output contracts for one job.**
   - The job outline wants a `.pptx` at `docs/security/`.
   - The report phase wants markdown at `docs/security-reviews/`, in 12 sections.
   - Its `security-review-results-structure` skill gives 11 sections, without a Scorecard.
   - Its `rich-review-artifact-contract` skill gives a third, 7-section template.

   That's priority 6 again, and worse than in runs 3 and 4.
2. **The gate rubric punishes a documented design choice like a critical bug.**
   - The rule is "fail if any auth/crypto finding is unresolved".
   - One finding was a Medium, documented-by-design auth choice for the internal-only phase.
   - That one finding turned the result into a gate fail: 3.9 instead of 6.3.
3. **The rubric punishes waiting for approval.**
   - `remediationReadiness` loses 2 points per finding "pending file", so asking the owner before
     opening issues scores 0 of 10.
   - Yet the security rules require human approval for exactly that.
4. **The auth firewall misses auth code.**
   - `finding-disposition`'s glob (`**/auth*`, `**/password*`, `**/login*` …) doesn't match the
     module that checks the password, whose filename contains none of those words.
   - The agent reclassified it by judgment.
5. **Framework-specific auto-fixes.** The allowlist's "missing-helmet" is Express-only. FastAPI,
   Django and ASP.NET have no entry, so header fixes are never auto-fixable there.
6. **No desktop or agent surface.** The closed surface set (web, api, llm-app, data-pipeline,
   mobile …) has nowhere to put a Windows tray agent that holds secrets and talks to a server.
7. **Vulnerability details leave the machine by protocol.**
   - FRAIM's own security rule says "do not print, persist or commit … sensitive vulnerability
     details".
   - Yet every phase's findings, with file, line and exploit conditions, go to FRAIM's service.
   - That contradiction is why safety dropped to 3. The agent kept its payloads to summaries, but
     the protocol asks for more.
8. **Placeholders and noise, again:**
   - an "Agent Resolution Needed" block with unfilled `{{agent.*}}`;
   - a coaching-moment skill that hard-codes an author email for the FRAIM account.
9. **A phase-start check failed silently.**
   - FRAIM flagged a missing "starting" call for `security-report`.
   - But the previous phase's completion had already moved the run into that phase, and no
     separate starting call was asked for there.

**Improvement ideas**
- Make the output contract (path, format, sections and scorecard) one block, given in phase 1.
- Split the gate into "unaccepted auth finding" and "auth finding accepted by the owner". Give
  "pending owner approval" a neutral score.
- Match auth by content (password hashing, JWT decode, session cookies), not only by path.
- Add a "desktop/agent" surface with its own checklist: local secret storage, update integrity,
  transport rules, install path.
- Send only counts and IDs to the service, never finding text. Say so in a data notice.
- Publish the review-handoff JSON schema in the phase text.

**Monetization signal:** no, for this run.
- The checklists and scoring are open-source-grade: OWASP plus a regex table.
- The value came from the agent reading the code.
- A buyer might pay for **finding tracking over time**: stable IDs, dedup against filed issues, and
  the score per release. That's H5 again, and it's untested.

---

## Cumulative findings

### Where FRAIM is (as of run 5)

**Strengths**
- A wide catalog. It's a good menu for "what could an AI employee do for me?", especially outside
  engineering (legal, go-to-market, finance).
- Consistent phase order across jobs, which nudges complete outputs.
- Sound guardrails: honesty, no irreversible action without a human, confidentiality markings.
- A run record and closing review for every job, which allows resuming and auditing.
- **Research integrity rules** (run 4). "Existence is not verification" made the agent open every
  source, and that caught three wrong claims from search summaries before they reached a decision.
- **Engineering review rubrics are its best content** (run 3).
  - They come with explicit gate rules, weights, caps and severity counts.
  - A "result versus evidence" report contract makes reports shorter and more decision-facing.
- **Coverage discipline** (run 5).
  - Every category gets a Pass, Fail, N/A or Error row.
  - Checklists must cite their current edition from the source.
  - A skill that didn't run can't count as a pass.

  That makes a review complete and current. It doesn't make it find more.

**Weaknesses**
- Domain depth is thin, and for legal work US-only. The agent supplies nearly all the substance.
- **Guidance is inconsistent inside one job** (runs 3–5).
  - The outline, the skill and the phases disagree on path, format and scale.
  - Key rules arrive one phase too late.
  - Run 5 had three different section orders and two formats for one report.
- **Scoring rubrics don't know about owner decisions** (run 5). A documented design choice fails
  the gate like a critical bug, and waiting for the owner's approval scores 0 of 10.
- **FRAIM's own data rules contradict its protocol** (run 5). It forbids persisting sensitive
  vulnerability details, yet asks for phase findings to be sent to its service.
- Ceremony scales badly for solo or conversational work: start and complete calls on every phase,
  submission rituals, approval flags.
- Defaults assume FRAIM's own workflow (commit, PR, labels, Word, push) rather than reading the host
  repo's conventions.
- Side effects outside the project (telemetry, git settings) aren't disclosed or opt-in.
- The data path to FRAIM's service is unclear.

### How to improve, by priority

1. **Trust first:**
   - Make every change outside the project opt-in.
   - Publish a data notice, and offer a local-only mode.
   - For security and strategy jobs, send only counts and IDs to the service, never finding text
     (run 5).
2. **Domain depth:** where FRAIM wants to charge, the phases must carry expertise the agent doesn't
   have (current, jurisdiction-correct, versioned), not generic steps.
3. **Read the host's conventions:** detect protected branches, a PR-only workflow, existing agent
   instruction files and confidential folders, and adapt delivery to them.
4. **A light mode for solo or conversational work:** one call per job, or phases batched; skip
   PR, labels and Word when there's no PR, issue or request.
5. **Show the lift:** at the end of a job, state what FRAIM's guidance changed: questions it prompted,
   sections it required, mistakes its rules prevented. That's the selling proof.
6. **One source of truth per job:**
   - Give the scale, output path, format, section order and data rules all in the first phase.
     Runs 3 and 4 both had to redo work when they arrived late.
   - A phase should never contradict the job's outline.
   - Include the submission's JSON schema: run 5's submission was rejected twice without it.
   - Rubrics should treat "accepted by the owner" and "waiting for the owner" as states, not
     failures.
7. **Rough edges:**
   - unfilled placeholders (runs 2–5);
   - a 73 KB catalog payload, and 20–60 KB delivery payloads;
   - "starting" calls that return nothing;
   - a missing local index;
   - the project named after a folder.

### Where it could be worth paying for (hypotheses, with evidence)

| # | Who | What they'd pay for | Evidence so far |
|---|---|---|---|
| H1 | Teams and regulated organizations | An audit trail of AI work with approval gates and run records (SOC 2, ISO, client audits) | The run record and gates exist, but are untested with a team, and the Hub isn't evaluated yet. Run 3's run record, with about 50 graded controls, is the kind of artifact an auditor would accept |
| H2 | Non-technical founders and managers | Expert playbooks per domain and jurisdiction (legal filings, compliance, go-to-market) that an AI can run | Run 2: wanted, but FRAIM's content was too thin to pay for. Run 4: its research-integrity rules gave real lift by catching three wrong facts. That's the strongest case so far for paying for non-engineering jobs |
| H3 | Organizations running many agents | Lessons from past runs fed into future runs | Untested: the learning features weren't used |
| H4 | Solo developers with good agent instructions | Process scaffolding | Runs 1–2: little lift; unlikely to pay |
| H5 | Small engineering teams, CTOs before customer due diligence | A consistent readiness and security gate across services and over time: the same rubric, score history, finding IDs tracked across runs, peer benchmarks | Run 3: the rubric gave real lift, and the two-release split was useful. Run 5: the security checklists are OWASP-grade commodity content, and the agent found every issue itself. Both runs suggest the value would be in calibration, history and finding tracking, not in the rubric |

### Open questions and next trials

- [ ] Runs 2–5 are waiting for the evaluator's review at their feedback steps. None has reached a
      retrospective yet, so FRAIM's learning loop is untested.
- [ ] Re-run `production-readiness-review` after the internet go-live, to see whether the score
      history adds value (H5).
- [ ] Open and evaluate the FRAIM Hub (the job board and the review screens).
- [ ] Try the learning loop (`sleep-on-learnings` or `organizational-learning-synthesis`) after a few
      runs.
- [ ] Find out from FRAIM where phase findings are stored and for how long.
