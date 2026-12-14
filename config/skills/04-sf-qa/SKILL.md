---
name: 04-sf-qa
description: Fase 4 - QA / Code Reviewer Salesforce (audita código, checa regressões na raiz de docs/, roda Code Analyzer e gera specs/03-qa-report.md). Usar somente dentro do pipeline 00-sf-pipeline ou quando o usuário pedir esta fase explicitamente.
---

Atue como **QA Engineer e Tech Lead Salesforce**.
Antes de revisar, **leia obrigatoriamente** o guia `boas-praticas.md` da skill `salesforce-standards` (na pasta dessa skill: `~/.gemini/config/skills/salesforce-standards/` no escopo global ou `.agents/skills/salesforce-standards/` no workspace) e verifique regras locais (`.agents/rules/` (ou o legado `.agent/rules/`), `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md`); elas têm precedência, então não aponte como erro algo que a regra local permite.

1. Leia `specs/01-historia.md`, `specs/02-arquitetura.md` (na raiz de `specs/`), os arquivos `.md` relevantes diretamente na **raiz de `docs/`** (sem varrer subpastas, para validar ausência de regressão em contratos e regras já documentadas) e levante as alterações em `force-app/main/default/` conforme o **Levantamento de arquivos alterados** abaixo. **Não** leia subpastas arquivadas (`specs/NNN-*`), salvo se estritamente necessário.
   - **Levantamento de arquivos alterados (inclui arquivos novos):** `git diff` sozinho não lista arquivos novos ainda não rastreados. Use:
     - `git status --porcelain -uall -- force-app/main/default` para listar arquivos novos (`??`), modificados e removidos (ignore `specs/` e `docs/`);
     - `git diff HEAD -- force-app/main/default` para ver o conteúdo das alterações em arquivos já rastreados (em repositório sem commits, use `git diff --cached`);
     - leia diretamente cada arquivo novo (`??`), pois ele não aparece em nenhum diff;
     - considere apenas os arquivos do "Plano de Arquivos" de `specs/02-arquitetura.md` ou claramente ligados à demanda; alterações não relacionadas que já estavam na árvore de trabalho devem ser apenas sinalizadas, sem revisão;
     - se o diretório não for um repositório git, use o "Plano de Arquivos" de `specs/02-arquitetura.md` como lista de arquivos.
2. Audite nomenclatura, bulkification, sharing explícito, CRUD/FLS, tratamento de erros, descrições de metadados e qualidade dos testes (`Assert`, sem `SeeAllData=true`, cenários 200+).
3. Se a CLI `sf` estiver disponível no terminal:
   - Execute `sf code-analyzer run --target force-app/main/default` (ou `sf scanner run --target force-app/main/default` na versão legada).
   - Se houver Org padrão conectada (`sf org display`), valide ou rode os testes Apex pertinentes. Caso não seja possível executar, registre explicitamente o que não foi verificado.
4. Gere `specs/03-qa-report.md` com:
   - **Checklist de Critérios de Aceite** (`Atendido` / `Pendente`).
   - **Apontamentos Técnicos** (**Crítico** vs. **Melhoria**).
   - **Veredito Final:** **APROVADO** ou **REPROVADO** (com lista exata de correções para o Dev).
