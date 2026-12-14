---
name: 04-dev-qa
description: Fase 4 - QA / Code Reviewer (audita código, checa regressões na raiz de docs/, executa testes/linters e gera specs/03-qa-report.md). Usar somente dentro do pipeline 00-dev-pipeline ou quando o usuário pedir esta fase explicitamente.
---

Atue como **QA Engineer e Tech Lead**.
Antes de revisar, garanta a aplicação do guia `boas-praticas.md` da skill `engineering-standards` (na pasta dessa skill: `~/.gemini/config/skills/engineering-standards/` no escopo global ou `.agents/skills/engineering-standards/` no workspace) e das regras locais (`.agents/rules/` ou legado `.agent/rules/`, `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md`); elas têm precedência, então não aponte como erro algo que a regra local permite — **leia do disco apenas o que ainda não estiver no contexto da sessão atual** (execução isolada, retomada ou após `/compact`).

1. Leia `specs/01-historia.md`, `specs/02-arquitetura.md` (na raiz de `specs/`) e os arquivos `.md` relevantes diretamente na **raiz de `docs/`** (sem varrer subpastas, para validar ausência de regressão em contratos e regras documentadas) — **apenas os que ainda não estiverem no contexto da sessão atual** (exceto em retomada ou após `/compact`) — e levante as alterações do código conforme o **Levantamento de arquivos alterados** abaixo. **Não** leia subpastas arquivadas (`specs/NNN-*`), salvo se estritamente necessário.
   - **Levantamento de arquivos alterados (inclui arquivos novos):** `git diff` sozinho não lista arquivos novos ainda não rastreados. Use:
     - `git status --porcelain -uall` para listar arquivos novos (`??`), modificados e removidos (ignore `specs/` e `docs/`);
     - `git diff HEAD` para ver o conteúdo das alterações em arquivos já rastreados (em repositório sem commits, use `git diff --cached`);
     - leia diretamente cada arquivo novo (`??`), pois ele não aparece em nenhum diff;
     - considere apenas os arquivos do "Plano de Arquivos" de `specs/02-arquitetura.md` ou claramente ligados à demanda; alterações não relacionadas que já estavam na árvore de trabalho devem ser apenas sinalizadas, sem revisão;
     - se o diretório não for um repositório git, use o "Plano de Arquivos" de `specs/02-arquitetura.md` como lista de arquivos.
2. Audite rigorosamente:
   - Aderência aos requisitos e à arquitetura aprovada;
   - Segurança (OWASP Top 10, validação de inputs, autenticação/RBAC, ausência de segredos hardcoded, ausência de vazamento de tokens/PII em logs);
   - Qualidade de código (clareza, tipagem estrita, ausência de queries N+1, tratamento de falhas e timeouts em integrações externas, limpeza de arquivos temporários);
   - Qualidade e cobertura real dos testes automatizados (asserções significativas, isolamento, cenários de erro e borda).
3. **Validações automatizadas no terminal (script unificado de QA + auto-detecção):**
   - **Regra prioritária (execução em 1 turno):** verifique primeiro se o repositório já possui um script unificado de QA (ex.: `scripts/qa_check.py`, `scripts/qa_check.mjs`, `scripts/qa_check.sh` ou o comando indicado nas regras locais) e **execute-o diretamente** (passando `--scope` quando suportado: `auto`/`backend`/`frontend`/`all`; force `all` se contratos compartilhados ou infraestrutura forem alterados).
   - **Se NÃO houver script unificado de QA no repositório:** **crie um** (`scripts/qa_check.py` ou equivalente na linguagem nativa da stack, sem dependências externas extras) cobrindo as validações abaixo e execute-o — deixando-o versionável no repositório para acelerar futuras execuções. O script criado deve:
     - Rodar todas as validações aplicáveis em 1 único comando compatível com o SO e `.venv`/ferramentas locais;
     - Imprimir **apenas 1 linha por passo** quando passar (ex.: `[PASS] <passo> (<resumo>) - <tempo>s`), descartando logs longos de sucesso;
     - Aplicar **fail-fast cirúrgico** (checks rápidos e estáticos antes dos pesados; em falha, exibir até ~45 linhas relevantes — *tail* para suítes de teste como `pytest` e *head* para compiladores/linters/build — e gravar o log completo em diretório temporário/ignorado pelo git);
     - Suportar `--scope` seletivo quando houver múltiplas camadas, executar eventuais auditorias estáticas determinísticas previstas nas regras locais (ex.: padrões proibidos, higiene da raiz de `specs/` sem quebrar os artefatos ativos da execução atual) e emitir `[SKIP]` explícito para ferramentas ausentes no ambiente.
   - **Evolução do script existente:** não altere o script para novos arquivos de teste dentro de diretórios já descobertos nem para checagens pontuais, mas **atualize o script e reexecute-o** sempre que a entrega introduzir um novo runner/framework de testes, uma nova pasta de testes fora da descoberta atual ou uma nova validação estática recorrente exigida pelo repositório.
   - **Auto-detecção pela stack (o que o script deve cobrir e fallback caso necessário):**
     - **Python:** `pytest` (`-q --tb=short --no-header`), `ruff` / `flake8`, `mypy` / `pyright`.
     - **TypeScript / JS / Next.js:** `npm test` / `pnpm test` / `node --test` / `vitest` / `jest`, `eslint`, `tsc --noEmit`, build check.
     - **Docker / Infra:** `docker compose config` (e validação de build quando viável no ambiente).
     - **Outras stacks:** execute os comandos de test/lint/build declarados no repositório.
   - Caso alguma validação não possa ser executada no ambiente atual (ex: daemon Docker parado, ferramenta/CLI ausente, falta de credencial externa), **registre explicitamente o que não foi verificado e o motivo**.
4. Gere `specs/03-qa-report.md` com:
   - **Checklist de Critérios de Aceite** (`Atendido` / `Pendente`).
   - **Evidências de Execução** (comandos executados e resultados; itens não executados).
   - **Apontamentos Técnicos** (**Crítico** vs. **Melhoria**, com arquivo e linha).
   - **Veredito Final:** **APROVADO** ou **REPROVADO** (com lista exata de correções para o Engineer).
