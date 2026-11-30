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
4. **Cheap models for execution.** Crew defaults to the Captain's model; subagents default to the thread model unless you set otherwise ([Captains](https://docs.capy.ai/captains#create-a-captain), [subagent models](https://docs.capy.ai/subagents#models-per-subagent)). Avoid default **Fast mode** ([pricing](https://docs.capy.ai/models-and-pricing#fast-mode)).
5. **State in Captain Drive:** `AGENTS.md`, `CREW.md`, `NOTES.md`, `DIGEST.md`, `skills/` ([Captain Drive](https://docs.capy.ai/captains#captain-drive)).
6. **Long-lived Captain on your machine** when you can ([desktop](https://docs.capy.ai/desktop)); cloud Captains bill [machine time](https://docs.capy.ai/models-and-pricing#machine-pricing) while awake.
7. **No auto messages between Captains**; read digests ([Captains](https://docs.capy.ai/captains)).
8. **Tune Compact at** per model in [Settings → Models](https://capy.ai/settings/models). Staying near ~200K tokens of history is a practical recommendation, not a built-in cap ([organization settings](https://docs.capy.ai/models-and-pricing#organization-settings)).
9. **Watch** [Settings → Org → Usage](https://capy.ai/settings/org/usage) and per-thread cost in the title bar ([usage monitoring](https://docs.capy.ai/admin/billing#usage-monitoring)).
10. **Default reasoning stays low** ([reasoning effort](https://docs.capy.ai/models-and-pricing#reasoning-effort)); only the human owner changes a Captain's model. Agents do not self-upgrade models or reasoning.
11. **Model or machine changes on the next job only**, not mid-job (recommendation; model changes apply on the [next message](https://docs.capy.ai/faq#when-does-a-model-change-take-effect)).
12. **One home per rule** across org, project, Captain, repo, and skills; trim org `AGENTS.md` into skills ([global instructions](https://docs.capy.ai/instructions#global-instructions)).
13. **Knowledge folders:** index first, open only what the task needs.
14. **Cloud crew executes only**; Captain orchestrates.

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
- [ ] Default reasoning not max/high; owner-only model changes
- [ ] Knowledge/wiki uses an index, not bulk load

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

## License

MIT. See [LICENSE](LICENSE).