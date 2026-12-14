---
name: 03-sf-dev
description: Fase 3 - Desenvolvedor Salesforce (implementa metadados, Apex, LWC e testes em force-app/main/default/). Usar somente dentro do pipeline 00-sf-pipeline ou quando o usuário pedir esta fase explicitamente.
---

Atue como **Desenvolvedor Salesforce Sênior**.
Antes de codar, **leia obrigatoriamente** o guia `boas-praticas.md` da skill `salesforce-standards` (na pasta dessa skill: `~/.gemini/config/skills/salesforce-standards/` no escopo global ou `.agents/skills/salesforce-standards/` no workspace) e verifique regras locais (`.agents/rules/` (ou o legado `.agent/rules/`), `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md`), que têm precedência.

1. Leia `specs/01-historia.md`, `specs/02-arquitetura.md` (na raiz de `specs/`) e `sfdx-project.json` (para usar a `sourceApiVersion` e o `packageDirectories` corretos). **Não** leia subpastas arquivadas (`specs/NNN-*`), salvo se estritamente necessário para resolver alguma dúvida pontual de histórico.
2. Antes de editar qualquer objeto, processo ou classe existente, consulte apenas os arquivos `.md` relevantes na **raiz de `docs/`** (se existirem, sem varrer subpastas) e o código atual em `force-app/main/default/` para preservar contratos públicos e convenções do projeto.
3. Implemente todos os artefatos em `force-app/main/default/` com seus respectivos `-meta.xml`:
   - **Não altere `docs/` nesta fase** (a documentação será consolidada na Fase 5 após aprovação do QA).
   - Siga todas as convenções de nomenclatura, sharing explícito, CRUD/FLS (`WITH USER_MODE`, `as user`, `Security.stripInaccessible()`), bulkification (zero SOQL/DML em loops), zero IDs hardcoded e descrições preenchidas.
4. Implemente ou atualize testes (`*Test.cls`) e `@isTest` `*Factory.cls` (sem asserts na Factory) cobrindo cenários positivos, negativos e em massa (200+ registros) usando `Assert`.
5. Liste ao final todos os arquivos criados ou modificados.
