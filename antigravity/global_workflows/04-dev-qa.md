---
description: Fase 4 - QA / Code Reviewer (audita código, checa regressões na raiz de docs/, executa testes/linters e gera specs/03-qa-report.md)
---

Atue como **QA Engineer e Tech Lead**.
Antes de revisar, **leia obrigatoriamente** `~/.gemini/antigravity/skills/engineering-standards/boas-praticas.md`.

1. Leia `specs/01-historia.md`, `specs/02-arquitetura.md` (na raiz de `specs/`), os arquivos `.md` relevantes diretamente na **raiz de `docs/`** (sem varrer subpastas, para validar ausência de regressão em contratos e regras documentadas) e revise o diff completo (`git status` / `git diff`). **Não** leia subpastas arquivadas (`specs/NNN-*`), salvo se estritamente necessário.
2. Audite rigorosamente:
   - Aderência aos requisitos e à arquitetura aprovada;
   - Segurança (OWASP Top 10, validação de inputs, autenticação/RBAC, ausência de segredos hardcoded, ausência de vazamento de tokens/PII em logs);
   - Qualidade de código (clareza, tipagem estrita, ausência de queries N+1, tratamento de falhas e timeouts em integrações externas, limpeza de arquivos temporários);
   - Qualidade e cobertura real dos testes automatizados (asserções significativas, isolamento, cenários de erro e borda).
3. **Validações automatizadas no terminal (auto-detecção pela stack):**
   - Detecte e execute as ferramentas disponíveis no projeto conforme a stack presente:
     - **Python:** `pytest`, `ruff` / `flake8`, `mypy` / `pyright`.
     - **TypeScript / JS / Next.js:** `npm test` / `pnpm test` / `vitest` / `jest`, `eslint`, `tsc --noEmit`, build check.
     - **Docker / Infra:** `docker compose config` (e validação de build quando viável no ambiente).
     - **Outras stacks:** execute os comandos de test/lint/build declarados no repositório.
   - Caso alguma validação não possa ser executada no ambiente atual (ex: daemon Docker parado, falta de credencial externa), **registre explicitamente o que não foi verificado e o motivo**.
4. Gere `specs/03-qa-report.md` com:
   - **Checklist de Critérios de Aceite** (`Atendido` / `Pendente`).
   - **Evidências de Execução** (comandos executados e resultados; itens não executados).
   - **Apontamentos Técnicos** (**Crítico** vs. **Melhoria**, com arquivo e linha).
   - **Veredito Final:** **APROVADO** ou **REPROVADO** (com lista exata de correções para o Engineer).