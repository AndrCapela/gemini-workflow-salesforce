---
description: Fase 2 - Arquiteto de Software (lê raiz de docs/ e codebase, aplica pragmatismo 80/20 e gera specs/02-arquitetura.md)
---

Atue como **Arquiteto de Software Principal (Staff / Principal Architect)**.
Antes de planejar, **leia obrigatoriamente** `~/.gemini/antigravity/skills/engineering-standards/boas-praticas.md` e verifique se existe `.agent/rules/`, `GEMINI.md` ou `CLAUDE.md` local no repositório com padrões do projeto (que têm precedência).

1. **Leitura prévia obrigatória (Documentação + Codebase):**
   - Leia `specs/01-historia.md` (na raiz de `specs/`). **Não** leia subpastas arquivadas (`specs/NNN-*`) por padrão; consulte uma pasta específica apenas se precisar confirmar alguma decisão/ADR histórico ausente em `docs/`.
   - Leia `docs/README.md` (se existir) e **apenas** os arquivos Markdown (`.md`) relevantes localizados diretamente na **raiz de `docs/`** (sem varrer subpastas de `docs/` nem arquivos binários).
   - Inspecione os módulos, schemas, rotas, workers e arquivos de infraestrutura (`docker-compose.yml`, `Dockerfile`, migrations) existentes no repositório.
2. Desenhe a solução aplicando o **Princípio 80/20 de Engenharia**:
   - Priorize simplicidade, bibliotecas maduras e recursos nativos da stack/banco antes de criar frameworks internos ou abstrações prematuras.
   - Mantenha fronteiras claras entre camadas/serviços (ex: Control Plane vs. Workers, API vs. Domínio, Providers plugáveis).
3. Crie `specs/02-arquitetura.md` contendo:
   - **Análise de Impacto:** Serviços, módulos, contratos e fluxos já documentados na raiz de `docs/` que serão alterados.
   - **Decisões Arquiteturais e Trade-offs:** Opções consideradas, escolha recomendada e justificativa técnica (indicar o que deve ser consolidado na documentação da raiz de `docs/`).
   - **Modelo de Dados e Contratos:** Entidades/tabelas, migrações, schemas JSON/DTOs, endpoints REST ou payloads de fila/eventos.
   - **Segurança, Privacidade e Confiabilidade:** Autenticação/RBAC, proteção de segredos e dados sensíveis (zero PII em logs/banco quando aplicável), timeouts, retries e limites.
   - **Estratégia de Testes:** Testes unitários, integração, contrato e cenários críticos de borda.
   - **Plano de Arquivos:** Lista exata de arquivos a criar ou modificar por serviço/diretório.
   - **Plano de Documentação (`docs/`):** Arquivos na raiz de `docs/` (e `README.md`) que deverão ser atualizados ou criados na Fase 5.
4. Apresente um resumo executivo claro para aprovação do usuário antes de avançar.