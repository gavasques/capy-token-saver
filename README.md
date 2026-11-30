[Versão em português (PT-BR)](README.pt-BR.md)

**Spend your model subscription on real work, not Captain bloat.** Orchestrate with one Captain, cheap crew threads, short rules, and skills loaded on demand.

**Install in one message:** Just ask your Captain to read and apply this: https://github.com/gavasques/capy-token-saver

## Paste this to your Captain

```text
Read https://github.com/gavasques/capy-token-saver (README and skill).

1) Copy skills/capy-token-saver/ into my Captain Drive at skills/capy-token-saver/ (create the folder if needed). If we use a repo for Captain rules instead, also copy it to .agents/skills/capy-token-saver/ in that repo.

2) Append AGENTS.md.snippet to this Captain's Drive AGENTS.md (merge without duplicating rules).

3) Add a crew execution model rule to this Captain's Drive CREW.md: default crew threads and mechanical subagents to our cheapest capable model; strong model only when you plan or review.

4) Run the audit steps in skills/capy-token-saver/SKILL.md and report what you changed.

5) Tell me the recommended Compact at values for my Captain model in Settings → Models.
```

## Manual install

| Artifact | Where it goes |
| --- | --- |
| `skills/capy-token-saver/SKILL.md` | Captain Drive: `skills/capy-token-saver/SKILL.md` ([Drive skills](https://docs.capy.ai/skills#drive-skills)). Optional for code: `.agents/skills/capy-token-saver/SKILL.md` in a repo ([repository skills](https://docs.capy.ai/skills#repository-skills)). |
| `AGENTS.md.snippet` | End of the Captain Drive `AGENTS.md` (crew threads do not read this file). |
| Model rule (in the prompt above) | Captain Drive `CREW.md` (every crew thread reads this every turn). |
| This README | Humans only; point your Captain at the GitHub URL. |

Org-wide defaults can also live in Drive **Organization** scope; project repos still use root `AGENTS.md` for repo conventions ([instructions](https://docs.capy.ai/instructions)).

## Guide (short)

1. **Captain = orchestrator.** It opens [crew threads](https://docs.capy.ai/captains) with a brief; workers live in crew threads and [subagents](https://docs.capy.ai/subagents). Side chats and `/fork` copy the whole conversation; crew threads start with only the brief ([split work](https://docs.capy.ai/async-work#splitting-work-side-chats-forks-subagents-and-captains)).
2. **One Captain per project or macro task**, not one per phase. Extra Captains replay context and burn subscription limits.
3. **Short `AGENTS.md` / `CREW.md`; long stuff in skills.** Skills expose only name + description until used ([skills](https://docs.capy.ai/skills)).
4. **Cheapest model for execution.** Crew threads and subagents run on the cheapest model that can do the job; strong model only for planning and review ([Captains](https://docs.capy.ai/captains#create-a-captain), [subagent models](https://docs.capy.ai/subagents#models-per-subagent)). Set this in `CREW.md` or when opening a thread. Avoid default **Fast mode** ([pricing](https://docs.capy.ai/models-and-pricing#fast-mode)).
5. **State in Captain Drive:** `AGENTS.md`, `CREW.md`, `NOTES.md`, `DIGEST.md`, `skills/` ([Captain Drive](https://docs.capy.ai/captains#captain-drive)).
6. **Long-lived Captain on your machine** when you can ([desktop](https://docs.capy.ai/desktop)); cloud Captains bill [machine time](https://docs.capy.ai/models-and-pricing#machine-pricing) while awake.
7. **No auto messages between Captains**; read digests ([Captains](https://docs.capy.ai/captains)).
8. **Tune Compact at** per model in [Settings → Models](https://capy.ai/settings/models). Staying near ~200K tokens of history is a practical recommendation, not a built-in cap ([organization settings](https://docs.capy.ai/models-and-pricing#organization-settings)).
9. **Watch** [Settings → Org → Usage](https://capy.ai/settings/org/usage) and per-thread cost in the title bar ([usage monitoring](https://docs.capy.ai/admin/billing#usage-monitoring)).
10. **Reasoning on execution:** default effort only; do not default to max, xhigh, or ultra ([reasoning effort](https://docs.capy.ai/models-and-pricing#reasoning-effort)). High is fine for planning and review. Only the human owner changes a Captain's model; agents do not self-upgrade.
11. **Model or machine changes on the next job only**, not mid-job (recommendation; model changes apply on the [next message](https://docs.capy.ai/faq#when-does-a-model-change-take-effect)).
12. **One home per rule** across org, project, Captain, repo, and skills; trim org `AGENTS.md` into skills ([global instructions](https://docs.capy.ai/instructions#global-instructions)).
13. **Knowledge folders:** index first, open only what the task needs.
14. **Cloud crew executes only**; Captain orchestrates.

## Captain memory

The Captain [rereads Drive on wake](https://docs.capy.ai/faq#does-a-captain-forget-things-in-a-long-conversation), not old chat. One **crew thread per parallel task**; do not stack jobs in the Captain composer. Keep a **NOTES.md** index (Open / Waiting on human / In progress + thread or Issue link). Refresh **DIGEST.md** when state changes ([digest](https://docs.capy.ai/captains#read-the-digest)). Track long-lived work on **Issues**; use a [scheduled automation](https://docs.capy.ai/automations) to sweep stale threads and update the digest (your cadence, not fixed in docs).

## Captains + threads

[Start with a thread](https://docs.capy.ai/faq#when-should-i-use-a-captain-instead-of-a-thread). **Promote to Captain** only when you already have a queue of work to orchestrate. Single-focus tasks stay on threads.

## Slow agents

Check **Settings → Capy** for **Concurrent subagents** and **Nested subagent depth**. Prefer [parallel vs stacked](https://docs.capy.ai/subagents) subagents with disjoint files. Enable project [snapshots](https://docs.capy.ai/environment#snapshots) so fresh crew or subagent machines skip repeat `initialize` boots. **Fast mode** is priority pricing, not faster setup ([Fast mode](https://docs.capy.ai/models-and-pricing#fast-mode)). Serial work in the Captain chat slows everything.

## Anti-patterns

Captains pinging each other, or a meta-Captain spawning more Captains, multiplies context. Use one Captain per macro task, crew threads for workers, and digest reads instead of Captain-to-Captain mail.

Full steps, audit checklist, and sources are in `skills/capy-token-saver/SKILL.md`.

## Quick checklist

- [ ] One Captain per project/macro task (not per phase)
- [ ] `AGENTS.md.snippet` on Captain Drive `AGENTS.md`
- [ ] Execution model written in `CREW.md`
- [ ] Skill installed under Drive `skills/capy-token-saver/`
- [ ] **Compact at** set on the Captain model
- [ ] Rule: no Captain-to-Captain pings unless asked
- [ ] Long-lived Captain on desktop/Dock when possible
- [ ] Usage page reviewed after a week
- [ ] Org `AGENTS.md` trimmed; templates moved to skills
- [ ] No duplicate rules across org / Captain / CREW
- [ ] Execution on cheapest model; strong model only for plan/review
- [ ] Default reasoning not max/xhigh/ultra on execution; owner-only model changes
- [ ] Knowledge/wiki uses an index, not bulk load
- [ ] (Large repo) OpenWiki in `openwiki/` with crew search-before-grep rule
- [ ] NOTES index + DIGEST updated; no multi-task Captain chat
- [ ] Threads for one-offs; Captain only with a real queue
- [ ] Project snapshots on; subagent limits reviewed in Settings → Capy

## Sources

Verified against [docs.capy.ai](https://docs.capy.ai/) (full text: [llms-full.txt](https://docs.capy.ai/llms-full.txt)):

- [Captains](https://docs.capy.ai/captains)
- [Skills](https://docs.capy.ai/skills)
- [Instructions (AGENTS.md)](https://docs.capy.ai/instructions)
- [Splitting work: side chat, fork, subagent, crew](https://docs.capy.ai/async-work#splitting-work-side-chats-forks-subagents-and-captains)
- [Models, Compact at, Fast mode](https://docs.capy.ai/models-and-pricing)
- [Subagents](https://docs.capy.ai/subagents)
- [Usage monitoring](https://docs.capy.ai/admin/billing#usage-monitoring)
- [Desktop / own machine threads](https://docs.capy.ai/desktop)

Recommendations (not hard product limits): ~200K Captain context target, one Captain per macro task instead of per phase, prefer local machine for long-lived Captains.

## For big projects: OpenWiki (optional)

For large repos, [OpenWiki](https://github.com/langchain-ai/openwiki) builds a **linked Markdown wiki in `openwiki/`** from the codebase (and can group multiple repos with `openwiki link`). Retrieval tools `openwiki_search` and `openwiki_read` return **compact search hits and selected sections**; they are **local, read-only, and model-free** ([Search your wiki](https://github.com/langchain-ai/openwiki#search-your-wiki)). OpenWiki says to use that retrieval for concrete questions, not as a routine first step on every task.

Capy is **not** on OpenWiki's [coding-agent integration table](https://github.com/langchain-ai/openwiki#coding-agent-integrations); treat it as optional repo infrastructure plus a crew rule to prefer wiki pages over wide repo scans.

**Install and generate (from the OpenWiki README quick start):**

1. Node.js **22.22.0+**, then `npm install -g openwiki`
2. Create the wiki inside the repo (pick one path):
   - **CLI:** in the repo, `openwiki --init` (configures a model provider on first run; writes to `openwiki/`)
   - **Coding agent with an OpenWiki integration** (Cursor, Claude Code, Codex, etc. on that machine): restart the agent and ask: `Initialize this repository's OpenWiki from the current source and tests.`
3. Commit `openwiki/` (and refresh with `openwiki --update` or the README's update prompt when code changes)
4. In **CREW.md** or the crew brief: search/read the wiki (`openwiki/` pages, or `openwiki_search` / `openwiki_read` when those tools are wired on the thread) before large `grep` or tree reads

Multi-repo services: see [Create wiki workspaces](https://github.com/langchain-ai/openwiki#create-wiki-workspaces).

## License

MIT. See [LICENSE](LICENSE).