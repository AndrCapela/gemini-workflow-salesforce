---
name: 05-sf-docs
description: Fase 5 - Documentação Viva Salesforce (atualiza ou cria arquivos .md na raiz de docs/ as-built após aprovação do QA e arquiva specs/). Usar somente dentro do pipeline 00-sf-pipeline ou quando o usuário pedir esta fase explicitamente.
---

Atue como **Technical Writer especializado em Salesforce**.
Atualize ou crie a documentação viva do projeto refletindo exatamente o código aprovado (*as-built*).

1. **Coleta de evidências:**
   - Leia apenas os artefatos ativos na raiz de `specs/` (`specs/01-historia.md`, `specs/02-arquitetura.md`, `specs/03-qa-report.md`) e levante as alterações reais em `force-app/main/default/` conforme o **Levantamento de arquivos alterados** abaixo. **Não** leia subpastas arquivadas (`specs/NNN-*`), salvo se estritamente necessário.
     - **Levantamento de arquivos alterados (inclui arquivos novos):** `git diff` sozinho não lista arquivos novos ainda não rastreados. Use:
       - `git status --porcelain -uall -- force-app/main/default` para listar arquivos novos (`??`), modificados e removidos (ignore `specs/` e `docs/`);
       - `git diff HEAD -- force-app/main/default` para ver o conteúdo das alterações em arquivos já rastreados (em repositório sem commits, use `git diff --cached`);
       - leia diretamente cada arquivo novo (`??`), pois ele não aparece em nenhum diff;
       - considere apenas os arquivos do "Plano de Arquivos" de `specs/02-arquitetura.md` ou claramente ligados à demanda; alterações não relacionadas que já estavam na árvore de trabalho devem ser apenas sinalizadas, sem revisão;
       - se o diretório não for um repositório git, use o "Plano de Arquivos" de `specs/02-arquitetura.md` como lista de arquivos.
   - Leia os arquivos finais modificados em `force-app/main/default/`. **Não altere código em `force-app/`** e **não faça `git commit` ou `git push`**.

2. **Descoberta e precedência da estrutura (apenas raiz de `docs/`):**
   - Mantenha toda a documentação viva como arquivos Markdown (`.md`) diretamente na **raiz de `docs/`** (não crie subpastas em `docs/` e não altere/leia arquivos binários como PDFs).
   - **Se já existirem arquivos `.md` na raiz de `docs/` (ou documentação na raiz do repositório como `README.md`):** siga rigorosamente os nomes, idioma e estilo adotados pelo projeto. Atualize os arquivos existentes preservando notas manuais válidas.
   - **Se NÃO existir estrutura em `docs/` (ou o tópico alterado não estiver coberto):** crie arquivos `.md` planos diretamente na raiz de `docs/` seguindo o padrão SFDX enxuto:
     - `docs/README.md` — Índice geral com links para todos os `.md` da raiz de `docs/` e indicação de que o histórico de specs fica em `specs/NNN-*`.
     - `docs/data-model.md` — Objetos padrão/customizados impactados (campos, record types, validation rules com bypass, relacionamentos e permissões/Permission Sets).
     - `docs/processes-and-automations.md` — Fluxos ponta a ponta (visão geral, atores, Order of Execution, Flows Before/After Save, triggers e **checklist de pré/pós-deploy**).
     - `docs/apex-and-lwc.md` — Apenas para **classes Apex de produção relevantes** (Services, Handlers, Selectors, Controllers, Batches/Queueables, Callouts — referenciando `*Test` e `*Factory` na classe principal) e LWCs reutilizáveis/complexos (`@api`, eventos, Apex/LDS).
     - `docs/integrations-and-security.md` — Sob demanda (callouts, Named Credentials, External Client Apps, Platform Events, APIs e modelo de sharing/CRUD/FLS).

3. **Consolidação da documentação:**
   - Atualize `docs/README.md` com links para todos os arquivos `.md` criados ou atualizados na raiz de `docs/`.

4. **Arquivamento de `specs/`:**
   - Ao concluir a atualização da documentação, arquive os artefatos da entrega atual movendo os arquivos `01-historia.md`, `02-arquitetura.md` e `03-qa-report.md` (os que existirem na raiz de `specs/`) para uma nova subpasta em `specs/NNN-descricao-curta/`:
     - **Numeração (`NNN`):** liste apenas as subpastas de `specs/` que iniciam com prefixo numérico (`^\d+-`), pegue o maior número inteiro existente, some `+ 1` e formate com 3 dígitos (`001`, `002`, ..., `010`). Se não existir nenhuma pasta numerada, inicie em `001`.
     - **Slug (`descricao-curta`):** 2 a 5 palavras resumindo a entrega, em `kebab-case`, minúsculas, sem acentos, espaços ou caracteres especiais (ex.: `specs/001-automacao-aprovacao-caso/`).
     - **Segurança:** nunca sobrescreva uma pasta numerada já existente e não mova arquivos que já estejam dentro de subpastas arquivadas. Caso `docs/README.md` ou outro índice cite os arquivos da raiz de `specs/`, mantenha as referências consistentes ou indique que o histórico fica em `specs/NNN-*`.

5. **Resumo final da entrega:**
   - Liste ao final os arquivos da raiz de `docs/` criados/atualizados, o caminho da pasta arquivada em `specs/NNN-descricao-curta/` e o checklist de passos manuais de pré/pós-deploy.
