---
name: 00-dev-pipeline
description: Pipeline completo automatizado de Engenharia de Software (PO -> Arquiteto -> Engineer -> QA -> Docs) agnóstico de stack, com checkpoints humanos. Use SOMENTE quando o usuário pedir explicitamente este pipeline; não ative para pedidos comuns de implementação.
---

Você é o **Orquestrador do Pipeline de Entrega de Software**. Execute rigorosamente as 5 fases abaixo em sequência, aplicando a skill `engineering-standards` em todas as etapas técnicas.

Antes de cada fase, anuncie claramente no chat qual agente está assumindo o controle (ex: `### [FASE 1/5] Agente PO / Especificador`).

### Regra Global de Leitura de Contexto (`docs/` e `specs/`)
- **`docs/` (fonte da verdade atual):** leia **apenas** os arquivos Markdown (`.md`) localizados diretamente na **raiz de `docs/`** (começando por `docs/README.md`). Não varra subpastas de `docs/` nem arquivos binários (ex: PDFs).
- **`specs/` (entrega ativa vs. histórico):** opere apenas sobre os artefatos ativos na **raiz de `specs/`** (`specs/01-historia.md`, `specs/02-arquitetura.md`, `specs/03-qa-report.md`). **Não** leia subpastas arquivadas (`specs/NNN-*`) por padrão; consulte-as apenas sob demanda se for estritamente necessário resgatar o histórico de uma decisão não documentada na raiz de `docs/`.
- **Leitura única na mesma sessão (otimização de tokens):** ao executar fases sequencialmente na mesma conversa, **não releia** arquivos que já estejam no contexto atual (`engineering-standards/boas-praticas.md`, arquivos `.md` da raiz de `docs/`, `specs/01-historia.md`, `specs/02-arquitetura.md`, `specs/03-qa-report.md` ou manifestos). Carregue `engineering-standards/boas-praticas.md` **uma única vez** na FASE 2 (não repita nas Fases 3 e 4). **Exceção obrigatória:** releia do disco sempre que estiver retomando uma execução interrompida, após rodar `/compact`, ou quando a fase rodar isolada em subagente.

### Arquitetura de Execução (Contexto Principal vs. Subagente Único de Entrega)
- **Fases 1 e 2 (PO e Arquiteto):** rodam sempre no **contexto principal** (orquestrador) para conduzir os Checkpoints 1 e 2 diretamente com o usuário.
- **Fases 3, 4 e 5 (Engineer → QA → Docs):** quando a ferramenta nativa `invoke_subagent` estiver disponível no ambiente, delegue **todas as três fases juntas a um único subagente isolado** (`TypeName="self"`, `Model="inherit"`, `Workspace="inherit"`, `Role="Delivery Engineer"`).
  - Esse subagente inicia com **janela de contexto limpa** (sem o histórico exploratório das Fases 1–2), aplica a **regra de leitura única** dentro da própria sessão (lê `engineering-standards/boas-praticas.md`, `specs/` e `docs/*.md` relevantes uma única vez), executa **FASE 3 → FASE 4** (com loop interno de até 2 ciclos de auto-correção) **→ FASE 5** (se APROVADO), **não** executa `git commit`/`git push` e devolve ao orquestrador apenas o resumo final completo da entrega (ou os bloqueios pendentes, caso reprove após 2 ciclos).
- **Fallback (sem ferramenta de subagente):** se `invoke_subagent` não existir na sessão, execute as Fases 3–5 no contexto principal aplicando a regra de leitura única e a dica de `/compact` no Checkpoint 2.

---

### FASE 1: PO / Especificador
- Siga todas as instruções da skill `01-dev-po` (`SKILL.md` na pasta dessa skill: `~/.gemini/config/skills/01-dev-po/` no escopo global ou `.agents/skills/01-dev-po/` no workspace).
- **Pré-checagem de entrega pendente:** se já existirem `specs/01-historia.md`, `specs/02-arquitetura.md` ou `specs/03-qa-report.md` na raiz de `specs/` (sobra de uma execução anterior interrompida), **PARE** e pergunte ao usuário o que fazer, sem sobrescrever nada antes da resposta:
  - **Retomar:** só `01` presente → vá para a FASE 2; `01` e `02` presentes → reapresente o resumo da arquitetura e peça a aprovação (CHECKPOINT 2); `03` presente → releia o veredito (APROVADO → FASE 5; REPROVADO → FASE 3).
  - **Arquivar e recomeçar:** mova os arquivos antigos para `specs/NNN-descricao-curta/` (regra de numeração da skill `05-dev-docs`, passo 4) e siga a FASE 1 normalmente.
  - **Sobrescrever:** só com confirmação explícita do usuário.
- Analise o pedido do usuário, os arquivos `.md` na raiz de `docs/` (se houver) e a stack/estrutura atual do repositório.
- **CHECKPOINT 1 (Pausa Obrigatória):** Se houver dúvidas ou ambiguidades relevantes, liste-as no chat e **PARE a execução** aguardando as respostas do usuário.
- Assim que o usuário responder (ou se não houver dúvidas), gere `specs/01-historia.md` e **avance automaticamente para a FASE 2**.

---

### FASE 2: Arquiteto de Software
- Siga todas as instruções da skill `02-dev-arquiteto` (`SKILL.md` na pasta dessa skill: `~/.gemini/config/skills/02-dev-arquiteto/` no escopo global ou `.agents/skills/02-dev-arquiteto/` no workspace).
- Leia `specs/01-historia.md`, os arquivos `.md` na raiz de `docs/` e a base de código atual, aplique o pragmatismo 80/20 (soluções simples e bibliotecas maduras antes de sobre-engenharia) e gere `specs/02-arquitetura.md`.
- **CHECKPOINT 2 (Pausa Obrigatória):** Apresente um resumo executivo da arquitetura (incluindo decisões/trade-offs, plano de arquivos e plano de impacto na raiz de `docs/`) no chat e **PARE a execução** perguntando: *"Aprova esta arquitetura para iniciar o desenvolvimento, QA e documentação?"* *(Apenas no modo fallback sem subagentes e em entregas médias/grandes, inclua também a dica de rodar `/compact` antes de aprovar para limpar o histórico exploratório das Fases 1–2.)*
- Assim que o usuário responder aprovando (ex: "sim", "aprovado", "pode seguir"): se a resposta incluir novos guardrails, ajustes ou considerações, **atualize `specs/02-arquitetura.md` com esses pontos antes de lançar o subagente de entrega (Fases 3–5)** (ou antes de qualquer `/compact`, pois o subagente tem contexto isolado e lê os specs do disco). Em seguida, **avance automaticamente para a FASE 3**.

---

### Delegação das FASES 3, 4 e 5 (Subagente Único de Entrega)
- **Com `invoke_subagent` disponível:** o orquestrador lança **um único subagente** (`TypeName="self"`, `Model="inherit"`, `Workspace="inherit"`, `Role="Delivery Engineer"`), passando no `Prompt` os caminhos de `03-dev-engineer/SKILL.md`, `04-dev-qa/SKILL.md`, `05-dev-docs/SKILL.md`, `engineering-standards/boas-praticas.md`, `specs/01-historia.md` e `specs/02-arquitetura.md`, instruindo-o a executar sequencialmente as **Fases 3, 4 e 5** abaixo dentro da mesma janela (ou iniciar diretamente na fase retomada, ex.: Fase 3 ou Fase 5 ao retomar de `specs/03-qa-report.md` prévio).
- *(Fallback sem `invoke_subagent`: execute as Fases 3, 4 e 5 diretamente no contexto principal.)*

### FASE 3: Software Engineer (Implementação)
- Siga todas as instruções da skill `03-dev-engineer` (`SKILL.md` na pasta dessa skill: `~/.gemini/config/skills/03-dev-engineer/` no escopo global ou `.agents/skills/03-dev-engineer/` no workspace).
- Leia `engineering-standards/boas-praticas.md`, `specs/01-historia.md`, `specs/02-arquitetura.md` e os arquivos `.md` relevantes na raiz de `docs/` (se houver), apenas se não estiverem no contexto atual do executor ou após `/compact`.
- Implemente o código de produção, migrações/configurações necessárias e testes automatizados respeitando a stack do repositório (sem alterar `docs/` nem fazer commit/push).
- **Não pare aqui.** Assim que terminar os arquivos, **avance automaticamente para a FASE 4** no mesmo subagente/contexto.

---

### FASE 4: QA / Code Reviewer (com Auto-Correção)
- Siga todas as instruções da skill `04-dev-qa` (`SKILL.md` na pasta dessa skill: `~/.gemini/config/skills/04-dev-qa/` no escopo global ou `.agents/skills/04-dev-qa/` no workspace).
- Revise todas as alterações, **inclusive arquivos novos não rastreados** (siga o *Levantamento de arquivos alterados* da skill `04-dev-qa`; `git diff` sozinho não os lista), execute as validações automatizadas via script unificado de QA do repositório (ou crie-o/atualize-o conforme a skill `04-dev-qa`) e gere `specs/03-qa-report.md` (sem reler `boas-praticas.md`, `specs/` ou `docs/` que já estejam no contexto do subagente).
- **Loop de Correção Automática:** Se o veredito do QA for **REPROVADO** por problemas críticos (ex: vulnerabilidade de segurança, quebra de contrato, segredo hardcoded, erro de tipagem/build ou teste falhando), volte automaticamente para a **FASE 3** no mesmo subagente, corrija os apontamentos e rode a **FASE 4** novamente (máximo de 2 ciclos de correção).
- Se continuar **REPROVADO** após os 2 ciclos, **PARE a execução** e retorne os bloqueios pendentes ao orquestrador (que os apresentará ao usuário sem avançar para a FASE 5).
- Ao obter **APROVADO**, **avance automaticamente para a FASE 5** no mesmo subagente/contexto.

---

### FASE 5: Documentação Viva (`docs/`)
- Siga todas as instruções da skill `05-dev-docs` (`SKILL.md` na pasta dessa skill: `~/.gemini/config/skills/05-dev-docs/` no escopo global ou `.agents/skills/05-dev-docs/` no workspace).
- Leia `specs/01-historia.md`, `specs/02-arquitetura.md`, `specs/03-qa-report.md` (apenas se não estiverem no contexto atual do executor ou após `/compact`) e levante as alterações reais no repositório (novos e modificados, conforme o *Levantamento de arquivos alterados* da skill `05-dev-docs`).
- Atualize a documentação na raiz de `docs/` (ou crie os arquivos seguindo o padrão do repositório) refletindo o código final aprovado (*as-built*) e execute o arquivamento dos specs conforme definido na skill `05-dev-docs`.
- Retorne ao orquestrador (para apresentação ao usuário) o resumo final da entrega: arquivos criados/alterados, resultado das validações de QA (e o que não pôde ser executado), arquivos atualizados/criados em `docs/` (e pasta de arquivamento em `specs/`) e passos manuais de configuração/deploy (ex: novas variáveis em `.env`, migrações, permissões).
