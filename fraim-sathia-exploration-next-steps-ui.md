# FRAIM Hub E2E flow: Hands-on: UX Findings

> Short on time? Jump to the **[Suggested next steps](#suggested-next-steps)**.

## Context

- **Who tested:** The incoming Chief Architect, acting as a **solopreneur customer**, which is a real situation for me.
- **When and how long:** 2026-12-14, about 3 hours.
- **What I did:**
  - Installed and set up the FRAIM Hub.
  - Onboarded the FRAIM repo itself as my project.
  - Hired employees: MANDy (manager), SWEn (software engineer), QA, and ASHLEY (executive assistant).
  - Used them to help me onboard as Chief Architect: fix  bugs, and so on.
- **What this is:** My own first-hand notes, cleaned up. It is a Sathia's view, not a formal usability study.
- **Code links:** Where I know which part of the system causes what I saw, I link to it. These links come from the read-only code review in this folder. They are labelled **[Code]**.

## Summary

The core idea works, and some moments were genuinely good:
- MANDy proposed next jobs.
- SWEn picked up a bug-fix job on its own.
- Agents talked to each other.
- The Kanban view exists.

But the **first hour is hard**. I did not know what to do next, setup was messy, and state got stuck. Once agents were running, I had **no sense of control**: I could not see cost, model or progress. They also did things on my machine (browser, Word, terminal windows) **without telling me first**. That last point is the most important one. It is a trust problem, not a polish problem.

Top five issues:

1. **No guided first-run.** After I described my project, nothing told me what to do next.
2. **Agents act on my machine without warning.** They take over the browser, open Word and flash terminal windows.
3. **No cost, model or speed visibility.** I can't see token spend, which model is used, or the effort level.
4. **Long periods of silence, then walls of text.** There is no live progress, and decisions are asked as essays.
5. **Inconsistent state.** I saw "Project onboarding needs to be run" after onboarding had completed, a wrong employee count, and I needed a hard restart. So...bugs.
6. Overall experience felt unpolished and a bunch of friction. Not something I would pay $249/mo for.

---

## 1. First-run and setup

| What I saw | Why it matters | Suggestion |
|---|---|---|
| Hard to know what to do next. I was clicking all over the place | A new user gives up in the first 10 minutes | A real First Run Experience (FRE): a short checklist with one obvious "next" button at each step |
| I described my project and then... what? | The most motivated moment is wasted | After the description, propose 2–3 starter jobs and a recommended first hire, ready to click |
| Agent CLI setup was messy | It is the first technical step, and it is where people drop off | One guided "connect an agent" flow with a live check of each step (installed, signed in, verified) |
| **Bug?** I had already set up the CLI per its own settings, but the Hub still said "Set up a Hub CLI agent before starting work" | The user does the right thing and is still blocked. This erodes trust | Re-check agent status when the warning shows, and offer a **"Check again"** button |
| The warning toast has no action. The setup link is in a different panel ("Go to Manager → AI Agents") | Extra navigation for a blocking step | Put the fix button **inside** the warning |
| I had to **hard restart** the Hub to clear an inconsistent state | Users will not know to do this | The Hub already detects the bad state in its own checks. It should offer "Restart Hub" as a suggested action |
| I wanted an "easy mode" | Beginners don't want to decide everything | An easy mode where everything optional is hidden, with sensible defaults, so I can go straight to work |

**[Code]** The Hub has an embedded first-run server ([src/first-run/](../../../src/first-run/)) and a `restart-to-latest` route ([src/ai-hub/server.ts:8130](../../../src/ai-hub/server.ts#L8130)). So the pieces for a guided setup and a self-restart already exist. They are not surfaced as one flow.

## 2. Overall look and feel

- **No polish.** It feels like an internal tool, not a product I pay for.
- **Text is too small** in many places.
- **No flow.** The user is left to decide everything.
- **No hints or help bubbles.** Example: the **Micro-Manage toggle has no tooltip**, so I was afraid to turn it on. **[Code]** The toggle button has no `title` or help text ([public/ai-hub/index.html:543](../../../public/ai-hub/index.html#L543)).
- **Lots of text to read.** SWEn in particular gave me information overload.

**[Code]** The whole front-end is one 20,600-line vanilla JS file plus a 7,300-line CSS file ([public/ai-hub/script.js](../../../public/ai-hub/script.js)). That makes consistent polish (type scale, spacing, components, tooltips) hard. A small design system or component layer would help a lot. See [02-components.md §2.4](02-components.md).

## 3. Talking to agents

### 3.1 Decisions are asked as essays

SWEn asked me for decisions on billing fixes (#2327, #2331, #2332) as several long paragraphs inside one message. I did what a busy manager does and answered: **"do what you think is best"**.

- **Why it matters:** A manager wants to decide quickly. Long text pushes them to delegate the decision back without reading it, and that defeats the review step.
- **Suggestion:** Show decisions as **structured choices**:
  - one card per decision;
  - recommended option pre-selected;
  - yes/no or pick-one buttons, like Claude's own ask-question UI;
  - "accept all recommendations" as one click.

### 3.2 Silence, then a wall of text

SWEn sat on the "in progress" ellipsis for about 3 minutes with **zero words**. I could not tell if it was working, stuck, or burning tokens. When it finally posted a one-line status update, that was good.

- **Suggestion:** Show short live progress all the time: what the agent is doing now (reading files, running tests), elapsed time, and a heartbeat.
- **[Code]** The UI **polls** the server for run state. There is no streaming (SSE or WebSocket) ([public/ai-hub/script.js:3-6](../../../public/ai-hub/script.js#L3)). The Hub does parse the agent's output stream ([src/ai-hub/hosts.ts:2767](../../../src/ai-hub/hosts.ts#L2767)), so the data for live progress exists on the server side.

### 3.3 Too slow, and no "instant" mode

I asked an agent to explain something simple. It sat there for over a minute and I lost interest.

- **Suggestion:** Add an **Instant mode** for questions and explanations. It should use a fast model, low effort and no job phases. Keep full jobs for real work.
- **Question:** Are all skills and jobs run on the same model and effort level? I could not see this anywhere. They probably should not be the same.

### 3.4 Micro-Manage toggle

When I turned it on, it shows all messages between agents and all tool calls. It is fun and useful **for me as a developer**. I'm not sure a non-technical client would want it.

- **Suggestion:**
  - Keep it, but give it a tooltip and a friendlier name.
  - Show a summarized "activity" view by default, with raw tool calls one click deeper.

## 4. Control, cost and trust

This is the section I care about most.

### 4.1 Agents act on my machine without telling me

- ASHLEY (executive assistant) **took over my browser** in a new window and browsed. I was not told this would happen. It felt creepy.
- I also saw **Word open** by itself, and once a **terminal window flashed** and closed. That was even more creepy.
- Later SWEn did the same: lots of windows popping up and closing while it ran its test suite.
- This **interfered with my day job**, because I was using the same machine.

**Why it matters:**
- The customer feels the product is doing things behind their back.
- For a business user, this is a reason to uninstall.

**[Code]** This behavior is by design today:
- Agents are started with all approval prompts turned off, for example `--dangerously-skip-permissions` and `--yolo` ([src/ai-hub/hosts.ts:2141-2216](../../../src/ai-hub/hosts.ts#L2141)).
- The Hub runs a shared, signed-in Chrome with remote debugging, which agents can drive ([src/ai-hub/managed-browser.ts](../../../src/ai-hub/managed-browser.ts)).

See [08-security.md](08-security.md) S1 and S14. The UI problem and the security problem have the same root.

**Suggestions:**
- **Tell me first.** On first use, a clear consent screen: "Your employees can open a browser, documents and terminals on this computer. Allow / Ask each time / Never."
- **Show it while it happens.** Put a visible indicator ("ASHLEY is using the browser") and a **stop** button in the Hub.
- **Keep it out of my way.** Use a separate browser window or profile that is clearly labelled, and avoid stealing focus.

### 4.2 I can't see cost, model or effort

- I don't know how many tokens I am spending, which is the same as cost.
- I can't see or control which model or effort level each employee uses.

**[Code]** Token accounting exists in the Hub ([src/ai-hub/usage-accounting.ts](../../../src/ai-hub/usage-accounting.ts)). Showing token cost is behind a feature flag that is **off by default** (`FRAIM_FF_SHOW_TOKEN_COST`, [src/config/feature-flags.ts:28-30](../../../src/config/feature-flags.ts#L28)). The quickest win may be to turn it on and design a proper cost view.

**Suggestions:**
- A cost meter per run and per employee, plus a daily or monthly total.
- A model and effort setting per employee, or per job type, with a recommended default.
- A budget limit with a warning.

### 4.3 "Approve and push to master" for an executive assistant

ASHLEY's travel plan came up for review with the options **Approve** and **Approve and push to master**.

- **Why it matters:** "Push to master" is a git term. It means nothing to a business user reviewing a travel plan.
- **[Code]** The review actions are the same for all jobs ([public/ai-hub/script.js:8876](../../../public/ai-hub/script.js#L8876)). They come from the shared delivery and review contract ([src/core/handoff-contracts.ts](../../../src/core/handoff-contracts.ts)).
- **[Inference]** ASHLEY saved the plan inside the code repo (`docs/business-ops/...`). That is probably also why the repo `docs/` folder contains business records (see [01-system-overview.md §1.4](01-system-overview.md)).
- **Suggestions:**
  - Use labels that fit the job type, for example "Approve and save" or "Approve and book".
  - Let non-engineering employees store deliverables outside the code repo.

### 4.4 What happens when I close my laptop?

The agents run on my machine. If I "leave the office", close the laptop, or board a plane with no wifi, the work stops.

See section 8 for my product idea on this.

## 5. State bugs and confusing status

| # | What I saw | Expected |
|---|---|---|
| B1 | "Set up a Hub CLI agent before starting work" shown although the CLI was already set up | Re-detect, or a "Check again" button |
| B2 | **"Project onboarding needs to be run"** kept showing, even while MANDy and SWEn were actively working on my tasks. MANDy's onboarding job showed **COMPLETE** (Sync → Scope → Write → Submit → Feedback → Retrospective) | The warning should clear when onboarding completes |
| B3 | Workaround for B2: I started **another** onboarding job and **cancelled** it. After that the warning was gone and I could add new employees | Should not need a workaround |
| B4 | MANDy was already working on my project (unsolicited), but MANDy's count in the left rail showed **0** | Counts match what is running |
| B5 | Inconsistent Hub state that needed a hard restart | The Hub offers a restart, or recovers itself |
| B6 | The QA employee said: "I didn't message SWEn directly because I couldn't tell which of the open sessions is theirs." | Agents can find each other's active session reliably |

**[Inference]** B2 to B5 look like UI projections drifting from the real run state. The Hub keeps state in several stores (conversation shards, run registry, deployment store), and the UI polls them. See [04-data-model.md §4.2](04-data-model.md). The architecture doc says "UI is a projection of server-owned state". These bugs suggest some projections are cached or computed separately and go stale.

## 6. Catalog and personalization

- **Don't show me every agent.** I don't need a Banking/KYC agent or a Banking Auditor. They clutter my view and make it harder to find the useful ones.
- **Suggestion:** Tailor the catalog to my business type, using what I told the Hub at onboarding. Hide irrelevant employees by default, with "show all" available.
- **[Code]** There are 25 personas and 263 jobs in 26 categories ([src/config/persona-hiring.ts](../../../src/config/persona-hiring.ts), [registry/jobs/ai-employee/](../../../registry/jobs/ai-employee/)). The project context from onboarding (`fraim/config.json`, project brief) could drive this filter.

## 7. Seeing my workforce

- **Kanban view:** I found it eventually. It is a good start (In progress / Waiting for you / Done, with "0 waiting for you · 3 running").
- **Make it more satisfying.** As a paying customer, I want watching my employees work to feel fun and engaging. Maybe a separate "fun view" or "office view".
- **Agents talking to each other** is genuinely cool. It would be even better if I could **watch that conversation happen**. Maybe I'm a micro-manager, maybe I'm bored while waiting, or maybe I just like to watch.
- **Names and identity.** I asked ASHLEY to check if SWEn was free for a weekend trip. ASHLEY explained that SWEn is an AI persona, not a colleague. That was funny, but it shows that personas feel very human. The UI should be clear about who is AI, and what each employee can and cannot do (calendar, email, browser).
- **Connectors.** ASHLEY could not check calendars or send invites because Google Calendar, Gmail and Slack were not authorized. The Hub should show missing connectors **before** I assign a task that needs them, with a one-click connect.

## 8. Product ideas and strategy questions

### 8.1 Remote, headless agent machines

- Today the Hub and the agents run on my laptop. This is a problem in three ways:
  - it interferes with my work;
  - it stops when the laptop closes;
  - customers usually have only one machine.
- **Idea:** Run the agents on a **headless agent box** in the cloud, provisioned by FRAIM (for example on Azure). The local Hub, and the FRAIMWorks.ai website, connect to it to show status.
- **Business angle:** A separate paid tier. "Your employees keep working when your laptop is closed."
- **[Code]** The Hub already has an optional auth token for "remote-exposed hubs" ([src/ai-hub/server.ts:3919](../../../src/ai-hub/server.ts#L3919)) and a remote gateway client ([src/ai-hub/remote-hub-gateway.ts](../../../src/ai-hub/remote-hub-gateway.ts)). But the Hub API is not safe to expose today (see [08-security.md](08-security.md) S1, S5). This would need the security work first.

### 8.2 Local and private models

- Not every agent needs Claude Opus. Support **local agents and models** (OpenCode-style, or local models on powerful machines like a DGX Spark).
- **Why:**
  - They can be faster and cheaper.
  - They are **private**. Some roles need that, for example brand research or brainstorming a secret product. I don't want an AI vendor to see that work, or to have it become training data.
- **[Code]** The Hub supports five host CLIs today (`codex`, `claude`, `gemini`, `copilot`, `antigravity`) ([src/ai-hub/types.ts:12](../../../src/ai-hub/types.ts#L12)). Adding a local-model host means adding an adapter in [src/ai-hub/hosts.ts](../../../src/ai-hub/hosts.ts).

### 8.3 Other channels

- Can agents talk to me through WhatsApp, Slack, Teams and so on?
- **[Code]** There is an early "OpenClaw" bridge for chat channels, but it is not wired into the product ([src/ai-hub/openclaw-bridge.ts](../../../src/ai-hub/openclaw-bridge.ts)).

### 8.4 Who is the target user?

- Who are we building for: a CIO, a CTO, startups? What about larger projects?
- **Why:** Several of my findings depend on the answer. For example, Micro-Manage is great for developers and noise for non-technical users. "Push to master" makes sense to an engineer, not to an executive.
- **Note:** I tested as a solopreneur. A solopreneur needs easy mode, cost control and a trustworthy, non-intrusive agent more than anything else.

### 8.5 Learning by doing

Is there a real project (for example a contract project) I could do using FRAIM? It would generate revenue, and it would let me learn the product deeply and suggest improvements from real use.

---

## Suggested next steps

Ordered by impact on a new customer, from my point of view.

### Now (next 2–4 weeks)

1. **Consent and visibility for machine actions** (4.1).
   - Ask before agents use the browser, documents or terminals.
   - Show a "working on your computer" indicator with a stop button.
   - Also fix the security root cause (S1, S14 in [08-security.md](08-security.md)).
2. **Fix the state bugs** B1–B6, especially "onboarding needs to be run" (B2) and the employee count (B4). Add a "Restart Hub" suggested action for detected bad states.
3. **Turn on cost visibility.** Enable and finish the token-cost view (`FRAIM_FF_SHOW_TOKEN_COST`), per run and per employee.
4. **Structured decisions.** Replace long decision paragraphs with decision cards (recommended option pre-selected, one-click accept).
5. **Quick UI hygiene:**
   - larger base font size;
   - tooltips on all toggles (Micro-Manage first);
   - action buttons inside warnings;
   - job-appropriate review labels (no "push to master" for non-code work).

### Next (1–3 months)

6. **First Run Experience and Easy Mode.**
   - Guided checklist from install to first completed job.
   - Recommended first hire and starter jobs based on the project description.
7. **Live progress.**
   - Stream agent activity to the UI instead of polling.
   - Show a short "doing now" line and a heartbeat.
8. **Instant mode** for quick questions, plus **model and effort settings** per employee or job type.
9. **Tailored catalog** based on business type, with irrelevant employees hidden by default.
10. **Connector readiness.** Show which connectors an employee needs before assigning work, with one-click connect.
11. **Front-end foundation.**
    - Introduce a small design system and component structure.
    - Start splitting the 20k-line `script.js`.
    - Without this, polish will not stick.

### Later (needs product decisions)

12. **Headless cloud agent boxes** as a paid tier. This depends on Hub security hardening first.
13. **Local and private model support** as a new host type.
14. **Chat channels** (Slack, Teams, WhatsApp) for talking to AI employees.
15. **A more engaging workforce view** ("office" or "fun view"), including watching agent-to-agent conversations.
16. **Decide the primary target user.** Then tune defaults (Micro-Manage, wording, level of detail) for that user.

## Open questions for the team

1. Is the unannounced browser, Word and terminal activity a known decision, or an accident of the permission-bypass setup?
2. Why is token cost hidden behind a feature flag? Is the number not trusted yet?
3. Which model and effort level does each employee use today, and who decides?
4. Is there a plan for remote or headless agent execution?
5. Who is the primary target user for the Hub?
6. Where should non-code deliverables (travel plans, business documents) be stored, if not in the code repo?
