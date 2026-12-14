# Melhores Práticas de Engenharia de Software (Agnóstico de Stack)

> **Regra de Precedência:** Caso o projeto ou cliente possua padrões próprios (ex: `.agents/rules/` (ou o legado `.agent/rules/`), `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md` ou guias internos), **os padrões locais têm prioridade máxima** sobre este documento.

---

## 1. Regras Universais

- **SEMPRE** prefira código simples, legível e modular em vez de abstrações prematuras (*KISS* e *YAGNI*).
- **SEMPRE** mantenha o diff mínimo e focado na demanda atual; não refatore arquivos não relacionados sem solicitação explícita.
- **SEMPRE** valide dados nas fronteiras do sistema (HTTP, filas, CLI, webhooks, arquivos) usando schemas tipados.
- **SEMPRE** trate erros de forma explícita retornando mensagens seguras ao cliente e contexto útil para diagnóstico interno.
- **NUNCA** faça hardcode de segredos, tokens, senhas, Client Secrets ou URLs específicas de ambiente no código-fonte.
- **NUNCA** registre tokens, credenciais ou dados sensíveis/PII em logs, stack traces expostos ao usuário ou relatórios persistidos indevidamente.
- **EVITE** "magic numbers" e strings mágicas espalhadas; extraia para constantes nomeadas, enums ou configuração.

---

## 2. Nomenclatura, Tipagem e Código Limpo

- Siga as convenções idiomáticas da linguagem em uso (`snake_case` em Python/SQL, `camelCase`/`PascalCase` em TypeScript/JS, `kebab-case` para rotas HTTP e arquivos de documentação).
- **Funções e métodos:** nomes que iniciam com verbos descrevendo claramente a ação (ex: `calculate_health_score`, `fetchOrgLimits`).
- **Booleanos:** prefixe com `is`, `has`, `can` ou `should` (ex: `is_active`, `hasPermission`).
- **Tipagem estrita:** habilite e respeite `strict` no TypeScript e *type hints* completos + validação (ex: Pydantic) no Python. Evite `any` ou retornos implícitos ambíguos.
- **Early Returns:** prefira validações de guarda no início da função para reduzir aninhamento excessivo de `if/else`.
- **Responsabilidade Única (SRP):** separe roteamento/HTTP (controllers), regras de negócio (services/domain), persistência (repositories) e integrações externas (adapters/clients).

---

## 3. Arquitetura, APIs e Contratos

- **Contratos Compartilhados:** em arquiteturas com múltiplos serviços (ex: API + Workers + Frontend), defina schemas formais e versionados para toda comunicação assíncrona ou síncrona.
- **APIs REST:**
  - Versione rotas públicas/internas (`/api/v1/...`).
  - Use códigos HTTP corretos (`200`, `201`, `202` para jobs assíncronos, `400/422` validação, `401/403` auth, `404`, `409`, `429`, `500`).
  - Padronize o envelope de erro (código interno, mensagem clara, detalhes de campo quando houver).
  - Paginação obrigatória em endpoints de listagem potencialmente grandes.
- **Desacoplamento de Provedores (Adapter Pattern):** isole dependências externas mutáveis (LLMs, gateways de pagamento, storage, auth) atrás de interfaces bem definidas, mantendo sempre uma implementação *mock* ou determinística para testes locais.

---

## 4. Banco de Dados e Persistência

- **Migrações Versionadas:** toda alteração de schema deve possuir migração versionada (ex: Alembic, Prisma, Flyway) reversível sempre que possível.
- **Performance:** evite queries `N+1` (use eager loading/joins), crie índices para colunas de filtro/ordenação frequentes e nunca carregue tabelas inteiras em memória sem paginação ou streaming.
- **Transações:** envolva operações compostas em transações explícitas garantindo atomicidade; evite manter transações abertas durante chamadas HTTP externas.
- **Segurança:** utilize sempre queries parametrizadas/ORM; nunca concatene input do usuário em strings SQL.

---

## 5. Segurança e Privacidade by Design

- **Autenticação & Autorização:** valide autenticação e permissão (RBAC / isolamento por tenant ou projeto) no backend em **todo** endpoint protegido — nunca confie apenas em ocultação no frontend.
- **Fluxos OAuth:** utilize **OAuth 2.0 com PKCE (`S256`)** e validação estrita de `state` contra CSRF.
- **Gestão de Segredos:** toda configuração sensível deve ser injetada via variáveis de ambiente e documentada (sem valores reais) em `.env.example`.
- **Processamento Efêmero (Zero Data Retention):** quando o sistema processar arquivos, código-fonte ou metadados sensíveis temporariamente, grave em diretório isolado por `job_id` e remova obrigatoriamente em bloco `finally` (tanto em sucesso quanto em erro).
- **Proteção contra Vulnerabilidades Comuns:** proteja contra XSS, CSRF, SSRF (valide domínios/URLs recebidos do usuário antes de fazer chamadas HTTP), Path Traversal e exposição indevida de stack traces em produção.

---

## 6. Workers Assíncronos, Filas e Integrações Externas

- **Operações Longas fora do Request HTTP:** qualquer coleta, processamento pesado, análise estática ou geração complexa deve rodar em background worker com rastreamento de status (`QUEUED`, `RUNNING`, `COMPLETED`, `FAILED`).
- **Timeouts Obrigatórios:** toda chamada HTTP externa, execução de subprocesso ou query crítica deve declarar timeout explícito.
- **Idempotência e Retries:** projete jobs para tolerar reexecução segura e aplique retry com backoff exponencial apenas para erros transitórios (ex: `429`, `502`, `503`, timeout), nunca para erros definitivos (`400`, `401`, `403`, `404`).
- **Respeito a Rate Limits:** verifique limites de APIs terceiras antes de operações em lote e respeite cabeçalhos `Retry-After`.

---

## 7. Frontend e Experiência do Usuário (UI/UX)

- **Separação de Estado e Apresentação:** mantenha componentes focados, reutilizáveis e desacoplados da camada de fetch/API.
- **Estados Completos:** toda tela/componente assíncrono deve tratar explicitamente os 4 estados: *loading*, *empty*, *error* (com ação de recuperação) e *success*.
- **Internacionalização (i18n):** quando o projeto for multi-idioma, **nunca** deixe textos de interface hardcoded nos componentes; centralize em dicionários de tradução.
- **Acessibilidade (a11y) e Limpeza:** utilize HTML semântico, labels em formulários, contraste adequado e remova `console.log()` de debug antes de finalizar.

---

## 8. Containers, Docker e Ambiente

- **Reprodutibilidade:** fixe versões principais de imagens base e gerenciadores de dependências (lockfiles versionados).
- **Imagens Enxutas e Seguras:** utilize multi-stage builds quando aplicável, `.dockerignore` adequado e evite incluir artefatos de dev/segredos na imagem final.
- **Healthchecks:** todo serviço crítico no `docker-compose.yml` (banco, cache, API) deve definir `healthcheck` e `depends_on` com condição saudável.

---

## 9. Testes Automatizados e Qualidade

- **Cobertura Significativa:** teste regras de negócio críticas, contratos de API, validações de erro, permissões e casos de borda — não apenas cobertura superficial de linhas.
- **Isolamento:** testes unitários não devem depender de internet, credenciais reais ou ordem de execução; utilize mocks, stubs e fixtures determinísticas.
- **Verificação Antes da Entrega:** rode a suíte de testes, linter e type-checker da stack do projeto antes de considerar a tarefa concluída.

---

## 10. Git e Documentação Viva

- Utilize **Conventional Commits** (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`).
- Mantenha artefatos temporários de especificação (`specs/`) fora do código de produção e documente decisões relevantes e contratos finais (*as-built*) em `docs/`.
