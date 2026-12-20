---
title: "From Coding Agents towards the Software Factory"
date: 2026-12-19
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### 1. Event Details

* **Event:** Technical Workshop — *From Coding Agents towards the Software Factory* (DurrowJones × AWS FCAJ)
* **Date:** Saturday, 19/12/2026
* **Venue:** AWS Vietnam Office, Bitexco Financial Tower, District 1, Ho Chi Minh City
* **Role:** Attendee

---

### 2. Technical Notes from the Sessions

#### Part 1 — Loop Engineering, Context Engineering & the Outer Harness
The workshop opened by distinguishing traditional chat-based prompting (*"you are the loop"*) from **Loop Engineering**, where the agent autonomously iterates through `Goal → Act (change code) → Observe (run tests) → Adjust (plan a fix) → Stop (goal met)`. A loop only terminates reliably when given a concrete, verifiable target—for instance, *"Stop when every unit test in the checkout suite passes"* rather than a vague *"Make checkout better"*.

Inside that loop, **Context Engineering** matters more than stuffing everything into the prompt (*"More context is not always better. The right context at the right time is"*):
* **Skill** injects specialized know-how on demand, while **Compact** trims stale conversation history.
* **Timers / events** trigger the loop, **MCP & APIs** give the agent tools, and a **Subagent** can act as an independent checker, with decisions persisted to `.md` files.

At the project level, teams shape an **Outer Harness** around the agent using four extension points plus enterprise governance:
1. **`CLAUDE.md`:** Repo-root coding standards, architecture rules, and test patterns read at every session start.
2. **`Skills`:** Reusable multi-step playbooks (deploy checklists, PR review flows, migration scripts).
3. **`MCP Integrations`:** Native access to Jira/Linear, Slack, databases, and internal APIs.
4. **`Hooks`:** Pre/post tool-call scripts (`pre-bash guard`, `post-write lint`, `audit log`)—like Git hooks, but for every agent action.
* **Governance Layer:** Allowed tools, permission modes, token/model cost controls, compliance audit trails (SOC2/GDPR), and repo/branch access boundaries.

---

#### Part 2 — Three Core Engineering Tensions We Discussed
Between technical sections, we held 5-minute group discussions around three real-world trade-offs:

* **Generation vs. Verification:** Code generation is now fast and cheap, while verification remains slow and expensive. If one AI handles `Plan → Code → Test → Review`, an early mistake compounds quietly. Citing a **2026 Qodo survey of 500 US developers**, **36%** reported that reviewing AI-generated code takes just as long as before—with *more mental effort*.
* **Power vs. Safety:** Agents sit on a spectrum from *Fixed tools* (safe, limited) to *Code in a sandbox* (powerful, contained) to *Unsandboxed code* (risky). A real case study from **PostHog (2026)** showed them maintaining **44 custom tools** before switching to letting agents write and run code inside an isolated **sandbox**.
* **Productivity vs. Learning:** Engineers build judgment by progressing through `Write code → Fix bugs → See the impact → Good judgment`. When AI automates entry-level coding, new graduates must intentionally practice debugging and system design so they can still tell when an AI is wrong.

---

#### Part 3 — Software Factory Architecture: StrongDM vs. DurrowJones
Running a coding agent locally on a laptop still leaves four of five steps to the human (`Choose task → AI types → Watch it work → Read diff → Merge`)—meaning **your attention is the limit**. A **Software Factory** moves manual overhead into scalable infrastructure built on three pillars:
1. **Work arrives from a queue** (Issues, Alerts, Slack) without anyone typing a prompt.
2. **Isolated, disposable workspaces** allow parallel agents to run safely without colliding.
3. **Automated verification runs before human review**—for example, across 100 concurrent AI changes, auto-verification routes 40 failures back to the AI to self-fix so humans only review the 60 passing ones.

We compared two real-world factory philosophies:
* **StrongDM's Non-Interactive Factory:** Humans only write *Specs* and *Scenarios*; agents loop until the test harness passes (under strict rules that humans neither write nor manually review code).
* **DurrowJones's 5-Gate Factory (deployed to European clients):** Agents execute `Interview → Triage → Plan → Tests Driven → Build → Review → UAT → Production`, while **a human owns accountability at all five decision gates (G1–G5)**: Product Owner (`G1`), Architect (`G2`), Developer (`G3`), Product Owner UAT (`G4`), and Release Manager (`G5`).

---

#### Part 4 — The Knowledge Hub, C4 Model & Core Human Capabilities
To keep humans and agents aligned on one shared **Context Graph**, DurrowJones organizes a version-controlled Git **Knowledge Hub**:

```text
knowledge-hub/
├── CLAUDE.md          # rules for the agent
├── .claude/           # shared skills & commands
├── 00-Overview/       # glossary, decision log
├── 01-Analysis/       # feature intakes, acceptance criteria (ACs)
├── 02-Design/         # ADRs & C4 architecture diagrams
├── 03-Code/           # coding standards
├── 04-Test/           # test cases & validation reports
└── 05-Deployment/     # operational runbooks
```

Walking through a single **Refund feature** across five steps (`Feature Intake → ADR → Agent Build → Validation Report → As-built + Runbook`) proved that **four of five steps are engineering work; only one is code generation**. Two hands-on exercises made this concrete:
* **Systems Thinking & ADR Exercise:** When a payment provider cannot partially refund a `$60` charge for a returned `$20` item, teams had 3 minutes in pairs to pick a policy (refund `$60` & recharge `$40`, issue `$20` store credit, or disallow partial refunds) and justify it in one sentence—captured as an ADR (*"A refund is a new ledger record — never an edit"*).
* **Engineering Judgement:** An agent produced `Code + 12 tests — All green ✓`, yet the validation report **BLOCKED** the release (only 2 of 4 ACs proven): a 10%-off order (`paid $54`) owed `$18` but refunded `$20`, violating `AC-04` (*refund follows what the customer actually paid*).

Finally, the speakers shared how they visualize architecture with the **C4 Model** (`Context → Containers → Components → Code`) and run an 8-step daily workflow (*Sync hub → Specify → Agent implements → Review → Correct → PR + CI → Merge + deploy → Capture decisions back to hub*). The session closed with a line that summed it up well: *"Code is produced by agents. Knowledge is engineered by people."*

---

### 3. Attendance Photo

![Software Factory Workshop Attendance](/images/4-EventParticipated/4.2-Event2/event2_checkin.jpg)

---

### 4. Personal Takeaways

* One thing I took away from the hands-on exercise is that all-green unit tests don't guarantee business correctness—checking the output against explicit **Acceptance Criteria (ACs)** and edge-case rules is where real engineering judgment matters.
* Putting effort upfront into shared project context (`CLAUDE.md`, ADRs, data contracts, C4 diagrams, and runbooks) pays off twice: it keeps our team aligned and makes AI coding agents far more reliable when working on the repo.
