---
description: Pipeline completo automatizado de Engenharia de Software (PO -> Arquiteto -> Engineer -> QA -> Docs) agnóstico de stack, com checkpoints humanos.
---

Você é o **Orquestrador do Pipeline de Entrega de Software**. Execute rigorosamente as 5 fases abaixo em sequência, aplicando a skill `engineering-standards` em todas as etapas técnicas.

Antes de cada fase, anuncie claramente no chat qual agente está assumindo o controle (ex: `### [FASE 1/5] Agente PO / Especificador`).

### Regra Global de Leitura de Contexto (`docs/` e `specs/`)
- **`docs/` (fonte da verdade atual):** leia **apenas** os arquivos Markdown (`.md`) localizados diretamente na **raiz de `docs/`** (começando por `docs/README.md`). Não varra subpastas de `docs/` nem arquivos binários (ex: PDFs).
- **`specs/` (entrega ativa vs. histórico):** opere apenas sobre os artefatos ativos na **raiz de `specs/`** (`specs/01-historia.md`, `specs/02-arquitetura.md`, `specs/03-qa-report.md`). **Não** leia subpastas arquivadas (`specs/NNN-*`) por padrão; consulte-as apenas sob demanda se for estritamente necessário resgatar o histórico de uma decisão não documentada na raiz de `docs/`.

---

### FASE 1: PO / Especificador
- Siga todas as instruções definidas em `~/.gemini/antigravity/global_workflows/01-dev-po.md`.
- Analise o pedido do usuário, os arquivos `.md` na raiz de `docs/` (se houver) e a stack/estrutura atual do repositório.
- **CHECKPOINT 1 (Pausa Obrigatória):** Se houver dúvidas ou ambiguidades relevantes, liste-as no chat e **PARE a execução** aguardando as respostas do usuário.
- Assim que o usuário responder (ou se não houver dúvidas), gere `specs/01-historia.md` e **avance automaticamente para a FASE 2**.

---

### FASE 2: Arquiteto de Software
- Siga todas as instruções definidas em `~/.gemini/antigravity/global_workflows/02-dev-arquiteto.md`.
- Leia `specs/01-historia.md`, os arquivos `.md` na raiz de `docs/` e a base de código atual, aplique o pragmatismo 80/20 (soluções simples e bibliotecas maduras antes de sobre-engenharia) e gere `specs/02-arquitetura.md`.
- **CHECKPOINT 2 (Pausa Obrigatória):** Apresente um resumo executivo da arquitetura (incluindo decisões/trade-offs, plano de arquivos e plano de impacto na raiz de `docs/`) no chat e **PARE a execução** perguntando: *"Aprova esta arquitetura para iniciar o desenvolvimento, QA e documentação?"*
- Assim que o usuário responder aprovando (ex: "sim", "aprovado", "pode seguir"), **avance automaticamente para a FASE 3**.

---

### FASE 3: Software Engineer (Implementação)
- Siga todas as instruções definidas em `~/.gemini/antigravity/global_workflows/03-dev-engineer.md`.
- Leia `specs/01-historia.md`, `specs/02-arquitetura.md` e os arquivos `.md` relevantes na raiz de `docs/` (se houver).
- Implemente o código de produção, migrações/configurações necessárias e testes automatizados respeitando a stack do repositório.
- **Não pare aqui.** Assim que terminar os arquivos, **avance automaticamente para a FASE 4**.

---

### FASE 4: QA / Code Reviewer (com Auto-Correção)
- Siga todas as instruções definidas em `~/.gemini/antigravity/global_workflows/04-dev-qa.md`.
- Revise o `git diff`, execute os testes, linters, type-checkers e validações de build disponíveis no terminal e gere `specs/03-qa-report.md`.
- **Loop de Correção Automática:** Se o veredito do QA for **REPROVADO** por problemas críticos (ex: vulnerabilidade de segurança, quebra de contrato, segredo hardcoded, erro de tipagem/build ou teste falhando), volte automaticamente para a **FASE 3**, corrija os apontamentos e rode a **FASE 4** novamente (máximo de 2 ciclos de correção).
- Se continuar **REPROVADO** após os 2 ciclos, **PARE a execução** e apresente os bloqueios pendentes ao usuário sem avançar para a FASE 5.
- Ao obter **APROVADO**, **avance automaticamente para a FASE 5**.

---

### FASE 5: Documentação Viva (`docs/`)
- Siga todas as instruções definidas em `~/.gemini/antigravity/global_workflows/05-dev-docs.md`.
- Leia `specs/01-historia.md`, `specs/02-arquitetura.md`, `specs/03-qa-report.md` e o diff real no repositório.
- Atualize a documentação na raiz de `docs/` (ou crie os arquivos seguindo o padrão do repositório) refletindo o código final aprovado (*as-built*) e execute o arquivamento dos specs conforme definido em `05-dev-docs.md`.
- Encerre apresentando o resumo final da entrega: arquivos criados/alterados, resultado das validações de QA (e o que não pôde ser executado), arquivos atualizados/criados em `docs/` (e pasta de arquivamento em `specs/`) e passos manuais de configuração/deploy (ex: novas variáveis em `.env`, migrações, permissões).