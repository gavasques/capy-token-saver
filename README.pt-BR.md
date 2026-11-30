[English README](README.md)

**Gaste a assinatura do modelo em trabalho de verdade, não em Captain inchado.** Um Captain orquestra; a execução vai em crew threads baratas, regras curtas e skills sob demanda.

**Instalação em uma mensagem:** Peça ao Captain para ler e aplicar: https://github.com/gavasques/capy-token-saver

## Cole isto no Captain

```text
Leia https://github.com/gavasques/capy-token-saver (README e skill).

1) Copie skills/capy-token-saver/ para o Drive do Captain em skills/capy-token-saver/ (crie a pasta se precisar). Se usarmos um repositório para regras do Captain, copie também para .agents/skills/capy-token-saver/ nesse repo.

2) Anexe AGENTS.md.snippet ao AGENTS.md do Drive deste Captain (sem duplicar regras).

3) Coloque no CREW.md do Drive uma regra de modelo: crew threads e subagentes mecânicos no modelo mais barato que der conta; modelo forte só para planejar ou revisar.

4) Execute a auditoria em skills/capy-token-saver/SKILL.md e reporte o que mudou.

5) Recomende valores de Compact at para o modelo do Captain em Settings → Models.
```

## Instalação manual

| Artefato | Onde fica |
| --- | --- |
| `skills/capy-token-saver/SKILL.md` | Drive do Captain: `skills/capy-token-saver/SKILL.md` ([Drive skills](https://docs.capy.ai/skills#drive-skills)). Opcional no código: `.agents/skills/capy-token-saver/SKILL.md` ([repository skills](https://docs.capy.ai/skills#repository-skills)). |
| `AGENTS.md.snippet` | Final do `AGENTS.md` do Drive do Captain (crew não lê este arquivo). |
| Regra de modelo (no prompt acima) | `CREW.md` do Drive (toda crew thread lê a cada turno). |
| Este README | Para humanos; o Captain usa a URL do GitHub. |

Padrões da org podem ficar no Drive em escopo **Organization**; convenções de repo continuam no `AGENTS.md` da raiz ([instructions](https://docs.capy.ai/instructions)).

## Guia (resumo)

1. **Captain = orquestrador.** Abre [crew threads](https://docs.capy.ai/captains) com um brief; o trabalho roda nas threads e em [subagentes](https://docs.capy.ai/subagents). Side chat e `/fork` copiam a conversa inteira; crew thread começa só com o brief ([split work](https://docs.capy.ai/async-work#splitting-work-side-chats-forks-subagents-and-captains)).
2. **Um Captain por projeto ou tarefa macro**, não um por fase. Captains extras repetem contexto e estouram limite de assinatura.
3. **`AGENTS.md` e `CREW.md` curtos; procedimentos em skills.** Skills carregam só nome e descrição até o uso ([skills](https://docs.capy.ai/skills)).
4. **Modelo mais barato na execução.** Crew e subagentes rodam no modelo mais barato que der conta do trabalho; modelo forte só para planejar e revisar ([Captains](https://docs.capy.ai/captains#create-a-captain), [subagent models](https://docs.capy.ai/subagents#models-per-subagent)). Defina no `CREW.md` ou ao abrir a thread. Evite **Fast mode** como padrão ([pricing](https://docs.capy.ai/models-and-pricing#fast-mode)).
5. **Estado no Drive do Captain:** `AGENTS.md`, `CREW.md`, `NOTES.md`, `DIGEST.md`, `skills/` ([Captain Drive](https://docs.capy.ai/captains#captain-drive)).
6. **Captain de longa duração na sua máquina** quando der ([desktop](https://docs.capy.ai/desktop)); Captain na nuvem cobra [machine time](https://docs.capy.ai/models-and-pricing#machine-pricing) enquanto acordado.
7. **Sem mensagens automáticas entre Captains**; leia digests ([Captains](https://docs.capy.ai/captains)).
8. **Ajuste Compact at** por modelo em [Settings → Models](https://capy.ai/settings/models). Mirar em ~200K tokens de histórico é recomendação prática, não um teto fixo do produto ([organization settings](https://docs.capy.ai/models-and-pricing#organization-settings)).
9. **Monitore** [Settings → Org → Usage](https://capy.ai/settings/org/usage) e o custo na barra do título de cada thread ([usage monitoring](https://docs.capy.ai/admin/billing#usage-monitoring)).
10. **Reasoning na execução:** esforço padrão; não use max, xhigh ou ultra como padrão ([reasoning effort](https://docs.capy.ai/models-and-pricing#reasoning-effort)). High vale para planejar e revisar. Só o dono humano muda o modelo do Captain; agentes não fazem self-upgrade.
11. **Troca de modelo ou máquina só no próximo job**, não no meio do job (recomendação; mudança de modelo vale na [próxima mensagem](https://docs.capy.ai/faq#when-does-a-model-change-take-effect)).
12. **Cada regra em um só lugar** entre org, projeto, Captain, repo e skills; enxugue o `AGENTS.md` da org para skills ([global instructions](https://docs.capy.ai/instructions#global-instructions)).
13. **Pastas de conhecimento:** leia o índice primeiro; abra só o que a tarefa precisa.
14. **Crew na nuvem só executa**; o Captain orquestra.

## Memória do Captain

O Captain [reler o Drive ao acordar](https://docs.capy.ai/faq#does-a-captain-forget-things-in-a-long-conversation), não o chat antigo. Uma **crew thread por tarefa paralela**; não empilhe jobs no composer do Captain. Índice no topo do **NOTES.md** (Open / Waiting on human / In progress + link da thread ou Issue). Atualize o **DIGEST.md** quando o estado mudar ([digest](https://docs.capy.ai/captains#read-the-digest)). Trabalho durável em **Issues**; [automação agendada](https://docs.capy.ai/automations) para varrer itens parados e refresh no digest (cadência sua; docs não fixam intervalo).

## Captains + threads

[Comece com thread](https://docs.capy.ai/faq#when-should-i-use-a-captain-instead-of-a-thread). **Promova a Captain** só quando já houver fila para orquestrar. Foco único fica na thread.

## Agents lentos

Confira **Settings → Capy**: **Concurrent subagents** e **Nested subagent depth**. Use [parallel vs stacked](https://docs.capy.ai/subagents) em arquivos disjuntos. [Snapshots](https://docs.capy.ai/environment#snapshots) no projeto evitam repetir `initialize` em máquinas novas. **Fast mode** é prioridade de cobrança, não setup mais rápido ([Fast mode](https://docs.capy.ai/models-and-pricing#fast-mode)). Trabalho serial no chat do Captain atrasa tudo.

## Anti-patterns

Captains se pingando ou um Captain criando outros Captains multiplica contexto. Um Captain por macro tarefa, crew para execução, digest em vez de mensagens entre Captains.

Passos completos, auditoria e fontes estão em `skills/capy-token-saver/SKILL.md`.

## Checklist rápido

- [ ] Um Captain por projeto/macro tarefa (não por fase)
- [ ] `AGENTS.md.snippet` no `AGENTS.md` do Drive
- [ ] Modelo de execução no `CREW.md`
- [ ] Skill em `skills/capy-token-saver/` no Drive
- [ ] **Compact at** no modelo do Captain
- [ ] Regra: sem ping entre Captains sem pedido
- [ ] Captain longo no desktop/Dock quando possível
- [ ] Usage revisada depois de uma semana
- [ ] `AGENTS.md` da org enxuto; templates em skills
- [ ] Sem regras duplicadas entre org / Captain / CREW
- [ ] Execução no modelo mais barato; forte só em plan/review
- [ ] Reasoning de execução sem max/xhigh/ultra; modelo só com o dono
- [ ] Wiki/conhecimento com índice, sem carga em massa
- [ ] (Repo grande) OpenWiki em `openwiki/` com regra de buscar na wiki antes de grep
- [ ] Índice no NOTES + DIGEST atualizado; sem fila de tarefas no chat do Captain
- [ ] Threads para one-offs; Captain só com fila real
- [ ] Snapshots no projeto; limites de subagent em Settings → Capy

## Fontes

Conferido em [docs.capy.ai](https://docs.capy.ai/) ([llms-full.txt](https://docs.capy.ai/llms-full.txt)):

- [Captains](https://docs.capy.ai/captains)
- [Skills](https://docs.capy.ai/skills)
- [Instructions (AGENTS.md)](https://docs.capy.ai/instructions)
- [Dividir trabalho](https://docs.capy.ai/async-work#splitting-work-side-chats-forks-subagents-and-captains)
- [Models, Compact at, Fast mode](https://docs.capy.ai/models-and-pricing)
- [Subagents](https://docs.capy.ai/subagents)
- [Usage monitoring](https://docs.capy.ai/admin/billing#usage-monitoring)
- [Desktop](https://docs.capy.ai/desktop)

Recomendações (não limites do produto): ~200K de contexto no Captain, um Captain por macro tarefa, Captain local para trabalho contínuo.

## Projetos grandes: OpenWiki (opcional)

Em repositórios grandes, o [OpenWiki](https://github.com/langchain-ai/openwiki) gera uma **wiki em Markdown linkada em `openwiki/`** a partir do código (e pode agrupar vários repos com `openwiki link`). As ferramentas `openwiki_search` e `openwiki_read` devolvem **trechos ranqueados e seções escolhidas**; são **locais, só leitura e sem chamada de modelo** ([Search your wiki](https://github.com/langchain-ai/openwiki#search-your-wiki)). O próprio OpenWiki diz para usar isso em perguntas concretas, não em todo job.

O Capy **não** aparece na [tabela de integrações](https://github.com/langchain-ai/openwiki#coding-agent-integrations); use como infra no repo + regra de crew para preferir a wiki a varreduras amplas.

**Instalar e gerar (quick start do README do OpenWiki):**

1. Node.js **22.22.0+**, depois `npm install -g openwiki`
2. Criar a wiki no repo (um caminho):
   - **CLI:** no repo, `openwiki --init` (primeira execução pede provedor de modelo; grava em `openwiki/`)
   - **Agente com integração OpenWiki** (Cursor, Claude Code, Codex, etc. naquela máquina): reinicie o agente e peça: `Initialize this repository's OpenWiki from the current source and tests.`
3. Faça commit de `openwiki/` (atualize com `openwiki --update` ou o prompt de update do README quando o código mudar)
4. No **CREW.md** ou no brief: buscar/ler a wiki antes de `grep` ou leitura em massa da árvore

Vários repos: [Create wiki workspaces](https://github.com/langchain-ai/openwiki#create-wiki-workspaces).

## Licença

MIT. Veja [LICENSE](LICENSE).