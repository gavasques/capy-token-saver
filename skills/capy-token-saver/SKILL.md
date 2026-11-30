---
name: capy-token-saver
description: Use when setting up or auditing Captains, crew threads, models, Compact at, or Drive rules to cut token and subscription usage without losing orchestration.
---

# Capy token saver

Follow these rules when you configure or audit a Captain setup. Prefer durable state in the Captain [Drive](https://docs.capy.ai/captains#captain-drive), not long chat history.

## Rule 1: Captain orchestrates; keep its context small

- The Captain **coordinates** crew threads and subagents. It does not implement features, run full test suites, or open every PR itself unless the human asks for a one-off exception.
- **Cloud crew threads** (and subagents doing execution) **receive, execute, and report**. They do not plan the portfolio, spawn other Captains, or re-orchestrate sibling threads.
- Each crew thread is a normal thread with its own [subagents](https://docs.capy.ai/subagents). Start **one crew thread per concrete item** (PR, ticket, fix, audit slice).
- Capy has no org-wide "max context 200K" toggle. The closest built-in control is **Compact at** on each model in [Settings → Models](https://capy.ai/settings/models): it sets how full the context gets before the thread **summarizes its history** ([organization settings](https://docs.capy.ai/models-and-pricing#organization-settings)).
- As a **recommendation**, tune **Compact at** so the Captain stays roughly around a ~200K-token working set (model limits vary; see the [models table](https://docs.capy.ai/models-and-pricing#models)).
- Add the same expectation to the Captain's Drive `AGENTS.md` so every wake remembers it. The Captain [rereads plan, rules, and crew state when it wakes](https://docs.capy.ai/faq).

## Rule 2: One Captain per project or macro task, not per phase

- **Do not** create separate Captains for plan, execute, review, and follow-up on the same initiative. Each Captain carries its own thread history plus context pulled from anything that messages it, which multiplies subscription use.
- Use **one Captain per project, product area, or macro task** (see [Captain examples](https://docs.capy.ai/captains#feature-captain)).
- Split **phases** into **crew threads** or **subagents**, not new Captains.
- Prefer **skills** for repeatable workflows so only name + description sit in context until the skill is used ([skills](https://docs.capy.ai/skills#the-skillmd-file)).

## Rule 3: Keep always-on instructions short

| File | Who pays for it |
| --- | --- |
| Captain Drive `AGENTS.md` | Every Captain request ([Captain Drive](https://docs.capy.ai/captains#captain-drive)) |
| Captain Drive `CREW.md` | Every crew thread, **every turn** |
| Repo root `AGENTS.md` | Every thread in that repo at start ([instructions](https://docs.capy.ai/instructions)) |
| Nested repo `AGENTS.md` | First time the agent touches that subtree ([nested AGENTS.md](https://docs.capy.ai/instructions#nested-agentsmd)) |
| Skills (`SKILL.md`) | Name + description always; full body only when used |

Put long procedures in **skills**, not in `AGENTS.md` or `CREW.md**.

**One home per rule.** Do not repeat the same rule in org Drive `AGENTS.md`, project rules, Captain `AGENTS.md`, `CREW.md`, and a skill. Duplicates bill on every file that loads them. Put templates and long procedures in a **skill**; leave a **1–3 line pointer** in the always-on file (for example "Use `$release` skill for ship steps").

## Rule 3b: Trim your org rules

Organization Drive root `AGENTS.md` applies to **every thread** in the org at thread start ([global instructions](https://docs.capy.ai/instructions#global-instructions)). A bloated org file taxes **every request**.

- Move **folder structures, naming conventions, PR templates, and playbooks** into **skills** under org or project Drive `skills/`.
- Keep org `AGENTS.md` to a handful of non-negotiables (tone, security, default reasoning/model policy pointers).
- Audit for **duplicate** lines across org, project, Captain, and repo `AGENTS.md` files; keep one canonical copy.

## Rule 4: Crew threads and subagents start cheap

From [Split work across agents](https://docs.capy.ai/async-work#splitting-work-side-chats-forks-subagents-and-captains):

| Kind | Starts with |
| --- | --- |
| **Crew thread** | Only the Captain's brief |
| **Subagent** | Only the prompt the parent agent writes |
| **Side chat** | Full copy of the conversation |
| **Fork** (`/fork`) | Full copy |
| **Fork summary** (`/fork-summary`) | Summary instead of full history |

- Open **crew threads** with a **tight brief**: goal, constraints, branch, definition of done, and where to report. Do not paste the Captain's full chat.
- Use **side chats** and **`/fork`** sparingly; they duplicate context.
- Prefer **`/fork-summary`** over `/fork` when you need a new thread but not the full transcript.

## Rule 5: Set execution models and reasoning explicitly

- **Execution crew and subagents** run on the **cheapest model that can do the job**. Use the **strong model only for planning and review** (write both defaults in Captain Drive `CREW.md` and repeat when opening a thread).
- **New Captain** crew threads use [that Captain's model unless you pick another](https://docs.capy.ai/captains#create-a-captain).
- **Subagents** [inherit the parent thread's model by default](https://docs.capy.ai/subagents#models-per-subagent); state a cheaper execution model in the brief for mechanical work.
- **Fast mode** uses the provider's priority tier at [higher per-token rates](https://docs.capy.ai/models-and-pricing#fast-mode). Do not leave Fast on by default for crew execution.
- Models support [reasoning effort](https://docs.capy.ai/models-and-pricing#reasoning-effort) through `max`. Do **not** default execution work to **max, xhigh, or ultra** reasoning. **High** reasoning is appropriate for planning and review when the human wants it.
- **Only the human owner** should change a Captain's model or bump reasoning. Agents must not self-upgrade to a pricier model or effort mid-initiative.
- A [model change takes effect when the agent reads the next message](https://docs.capy.ai/faq#when-does-a-model-change-take-effect). **Policy:** apply model or machine changes only when **starting the next job**, not mid-job; mid-job switches duplicate context and waste tokens (recommendation).

## Rule 6: Durable state lives in Captain Drive

Store plans and rules in the Captain Drive ([layout](https://docs.capy.ai/captains#captain-drive)):

| File | Purpose |
| --- | --- |
| `AGENTS.md` | Captain-only rules (crew does **not** read this) |
| `CREW.md` | Rules every crew thread reads each turn |
| `NOTES.md` | Plan and working notes |
| `DIGEST.md` | Digest surfaced in the **Digest** tab |
| `skills/` | Procedures (this skill, release checklists, etc.) |
| `reports/`, `renders/`, `handoffs/` | Artifacts from crew threads |

Tell the Captain to update these files when rules change instead of relying on old chat messages.

**Notes / knowledge folders** (wiki trees, `references/`, large Drive folders): maintain an **index** file (README or `INDEX.md`). Agents **read the index first** and open **only** the files the task needs. Never bulk-read or paste the whole vault into context.

## Rule 7: Where the Captain runs

- [Threads on your own computer](https://docs.capy.ai/models-and-pricing#what-uses-capy-credits) incur **no machine-time** charge on Capy credits (model tokens still follow your connections).
- A [cloud Captain's machine sleeps between turns](https://docs.capy.ai/captains#create-a-captain) but still uses [machine time](https://docs.capy.ai/models-and-pricing#machine-pricing) while awake.
- **Recommendation:** run **long-lived Captains** on a paired desktop machine or [Dock](https://docs.capy.ai/desktop); use **cloud** Captains for short delegated bursts and let cloud machines sleep.

## Rule 8: Captain memory (not chat)

The Captain [rereads its plan, rules, and crew state each time it wakes](https://docs.capy.ai/faq#does-a-captain-forget-things-in-a-long-conversation). Durable memory lives in [Captain Drive](https://docs.capy.ai/captains#captain-drive), not in the chat transcript.

- **Do not** treat the Captain thread as a task backlog. A new message in the Captain chat grows billed context and can push earlier work aside.
- **One crew thread per parallel task** (or one tracked Issue). The Captain briefs, tracks, and digests; workers run in crew threads with [only the brief](https://docs.capy.ai/async-work#splitting-work-side-chats-forks-subagents-and-captains).
- **`NOTES.md`:** keep a short index at the top, for example **Open**, **Waiting on human**, **In progress**, each line pointing at the crew thread code or Issue. Details stay in `reports/` or the thread, not in a giant NOTES dump.
- **`DIGEST.md`:** the Captain [rewrites the digest when the crew's state changes](https://docs.capy.ai/captains#read-the-digest). Update it when status moves; the **Digest** tab mirrors this file.
- **Durable work that must survive a detour:** file it on the **Issues** page in the app ([sidebar](https://docs.capy.ai/threads#organize-the-sidebar)) and assign the Captain when you want it in their queue. Chat alone does not replace an Issue record.
- **Stuck sweep (recommendation):** a [scheduled automation](https://docs.capy.ai/automations) on the project can scan idle crew threads or open Issues, refresh `DIGEST.md`, and post a steer to the Captain. Pick the schedule cadence in the automation trigger; docs do not prescribe one interval.

## Rule 9: Captains + threads

[FAQ: When should I use a Captain instead of a thread?](https://docs.capy.ai/faq#when-should-i-use-a-captain-instead-of-a-thread)

- **Default:** a normal **thread** for focused, single-stream work (one PR, one bug, one spike).
- **Promote to Captain** when you keep asking it to **start other threads** or you want **one place** to see work across them.
- **Not everything is a Captain.** Over-Captaining multiplies Drive files, digest traffic, and orchestration overhead.
- Crew threads remain the execution surface; the Captain is the coordinator.

## Rule 10: Slow agents (parallelism and boot time)

Slowness is often **too many fresh machines**, **deep subagent trees**, or **serial work in the Captain chat**, not the model label alone.

- **Settings → Capy** (Org tab): review **Concurrent subagents** and **Nested subagent depth** for your workspace. Capy documents subagents [up to three levels deep](https://docs.capy.ai/subagents); parallel vs stacked split is in [Parallel vs stacked](https://docs.capy.ai/subagents#parallel-vs-stacked).
- **Parallel subagents** only when they touch **disjoint** parts of the codebase; otherwise **stack** (docs: when in doubt, stack).
- **Fresh subagent machines** pay full project setup (`initialize`) unless the project restores a [snapshot](https://docs.capy.ai/environment#snapshots) (roughly 1 to 2 seconds vs full clone plus `initialize`). Turn on snapshots in the project **Dev environment** when crews spawn many fresh writers.
- **`initialize`** runs on fresh clones and snapshot builds ([environment](https://docs.capy.ai/environment#initialize)); bake heavy installs there, not on every steer.
- **Fast mode** is the provider **priority tier** at [higher per-token rates](https://docs.capy.ai/models-and-pricing#fast-mode). It does not skip machine setup or dependency install.
- **Captain doing implementation in its own chat** serializes everything and inflates Captain context. Delegate to crew threads or subagents.

## Rule 11: Anti-patterns

- **Captains messaging each other** for status ([Captains can read and message each other](https://docs.capy.ai/captains)): default **digest-only** unless the human asks.
- **"Chief of staff" Captain** that freely **creates or commands other Captains**: each Captain carries its own context, crew, and Drive. One orchestrator per macro task; spawn **crew threads**, not more Captains.
- **Phase Captains** (plan vs build vs review) on the same initiative: merge into one Captain plus crew threads (see Rule 2).

## Rule 12: Watch usage

- Org: [Settings → Org → Usage](https://capy.ai/settings/org/usage) shows spend by member, model, and thread ([usage monitoring](https://docs.capy.ai/admin/billing#usage-monitoring)).
- Each thread shows cost in the **title bar** ([usage monitoring](https://docs.capy.ai/admin/billing#usage-monitoring)).

## Optional: big repos with [OpenWiki](https://github.com/langchain-ai/openwiki)

Use when the codebase is too large for ad-hoc search in every crew thread.

[OpenWiki](https://github.com/langchain-ai/openwiki) is a CLI that **writes and maintains agent documentation** for a repository as a **linked Markdown wiki** under `openwiki/`, with optional **workspace search** across linked repos (`openwiki link`).

**Why it fits token saving:** OpenWiki documents `openwiki_search` and `openwiki_read` as **local, read-only, model-free** retrieval: search returns compact ranked hits; read pulls **only the sections you pick**. It is **optional context**, not something to run at the start of every task ([Search your wiki](https://github.com/langchain-ai/openwiki#search-your-wiki)).

**Capy note:** OpenWiki's packaged `integrations install` targets other coding agents ([table](https://github.com/langchain-ai/openwiki#coding-agent-integrations)); there is no Capy row. Practical pattern for Capy crews:

1. **Generate once** in the repo (see README quick start): Node **22.22.0+**, `npm install -g openwiki`, then either `openwiki --init` in the repo or, on a machine with a supported integration, ask: `Initialize this repository's OpenWiki from the current source and tests.`
2. **Commit** `openwiki/`; refresh after code changes with `openwiki --update` or the README's update prompt ([Keep your wiki current](https://github.com/langchain-ai/openwiki#keep-your-wiki-current)).
3. **Point crew threads** at the wiki in `CREW.md`: use `openwiki/quickstart.md` as the index, prefer search/read tools when available, otherwise open **only** the relevant `openwiki/*.md` sections instead of repo-wide grep.

## Install this skill

**Drive (recommended for Captains):** copy this folder to `skills/capy-token-saver/SKILL.md` in the Captain's Drive (or org/project Drive scope). Drive skills live at `skills/<folder>/SKILL.md` ([Drive skills](https://docs.capy.ai/skills#drive-skills)).

**Repository:** copy to `.agents/skills/capy-token-saver/SKILL.md` at the repo root ([repository skills](https://docs.capy.ai/skills#repository-skills)). Capy does not read arbitrary `skills/` paths inside repos.

Append `AGENTS.md.snippet` from [github.com/gavasques/capy-token-saver](https://github.com/gavasques/capy-token-saver) to the Captain Drive `AGENTS.md`. Merge the model rule into `CREW.md`.

## Audit an existing setup

Run these steps when a human asks to reduce token burn:

1. **Inventory Captains** in the project. List name, model, machine (cloud vs device), and crew size.
2. **Merge phase-Captains:** if multiple Captains share one initiative (plan vs build vs review), propose collapsing to **one Captain** and moving phases to crew threads. Archive or demote extras ([demote](https://docs.capy.ai/captains#demote-or-delete-a-captain)).
3. **Convert area-Captains to crew threads:** if a "Captain per folder/service" only executes work, demote or re-home that work as crew threads under the project Captain.
4. **Trim Drive files:** shorten `AGENTS.md` and `CREW.md`; move long playbooks into `skills/`. Confirm repo root `AGENTS.md` is lean ([lean root](https://docs.capy.ai/instructions#a-lean-root-agentsmd)).
5. **Trim org rules:** shorten organization Drive `AGENTS.md`; move templates and naming docs into skills; remove duplicates across org, project, Captain, and repo files.
6. **Dedupe rules:** ensure each policy lives in exactly one always-on file; replace copies elsewhere with one-line pointers.
7. **Set execution model:** update `CREW.md` with the cheapest capable execution model and the strong model for plan/review only; default execution reasoning below max/xhigh/ultra; verify new crew threads use it. State the cheap model in subagent briefs.
8. **Model policy:** confirm only the owner changes Captain model; add "no self-upgrade" and "changes only on next job" to Captain `AGENTS.md` if missing.
9. **Set Compact at:** with org admin access, open [Settings → Models](https://capy.ai/settings/models), set **Compact at** on the Captain's model (and other expensive defaults) so history compacts earlier.
10. **Add anti-spam rules:** no automatic Captain-to-Captain messages; digest-only unless asked.
11. **Knowledge folders:** add or fix an index; remove habits that load entire folders.
12. **Machine check:** if the Captain is long-lived on cloud, recommend moving it to a paired device; confirm cloud crew machines are not held awake unnecessarily.
13. **Big repo (optional):** if crews still scan huge trees, consider [OpenWiki](https://github.com/langchain-ai/openwiki): init wiki, commit `openwiki/`, add crew rule to search/read wiki pages first.
14. **Captain memory:** add NOTES index + DIGEST discipline; stop using Captain chat as a multi-task queue.
15. **Threads vs Captain:** demote extra Captains that only run one-off threads; keep single-focus work on threads.
16. **Slow agents:** confirm project snapshots; review **Concurrent subagents** / **Nested subagent depth** under Settings → Capy; reduce parallel fresh machines.
17. **Report:** summarize changes, link [Usage](https://capy.ai/settings/org/usage), and suggest watching per-thread cost in the title bar for a week.

## Sources

All product behavior above is documented at [docs.capy.ai](https://docs.capy.ai/). Key pages:

- [Captains](https://docs.capy.ai/captains)
- [Skills](https://docs.capy.ai/skills)
- [Instructions / AGENTS.md](https://docs.capy.ai/instructions)
- [Splitting work (crew, subagents, fork, side chat)](https://docs.capy.ai/async-work#splitting-work-side-chats-forks-subagents-and-captains)
- [Models, Compact at, Fast mode, subagent models](https://docs.capy.ai/models-and-pricing)
- [Subagents](https://docs.capy.ai/subagents)
- [FAQ: Captain memory, thread vs Captain](https://docs.capy.ai/faq#captains)
- [FAQ: when model change takes effect](https://docs.capy.ai/faq#when-does-a-model-change-take-effect)
- [Environment: initialize and snapshots](https://docs.capy.ai/environment)
- [Automations](https://docs.capy.ai/automations)