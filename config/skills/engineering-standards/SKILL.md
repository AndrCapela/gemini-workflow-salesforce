---
name: engineering-standards
description: Padrões universais de arquitetura de software, desenvolvimento limpo, segurança, APIs, workers assíncronos, containers e testes. Ativar ao trabalhar em projetos multi-stack (Python, TypeScript/Next.js, Node, Docker, APIs REST, sistemas distribuídos, etc.).
---

# Padrões de Engenharia de Software (Multi-Stack)

## Precedência de Regras
1. **Padrões do Repositório / Cliente** (ex: `.agents/rules/` (ou o legado `.agent/rules/`), `AGENTS.md`, `GEMINI.md` ou `CLAUDE.md` ou docs locais) têm prioridade máxima.
2. **Diretrizes Globais abaixo e o guia complementar `boas-praticas.md`** aplicam-se sempre que não houver regra conflitante no repositório.

## Referência Obrigatória
Antes de projetar arquiteturas, gerar código ou executar Code Review/QA, **leia obrigatoriamente** o arquivo complementar localizado junto a esta skill:
- `boas-praticas.md` (na mesma pasta desta `SKILL.md`: `~/.gemini/config/skills/engineering-standards/` no escopo global ou `.agents/skills/engineering-standards/` no workspace)

## Pilares Essenciais (Resumo Rápido)
1. **Pragmatismo 80/20 (Simplicidade Primeiro):** Prefira recursos nativos da stack, bibliotecas consolidadas e design modular simples antes de abstrações complexas ou sobre-engenharia.
2. **Segurança & Privacidade by Design:** Zero segredos/chaves hardcoded, validação rigorosa de entradas, privilégio mínimo (RBAC), nunca logar tokens ou PII e descarte garantido de dados temporários sensíveis.
3. **Contratos Explícitos e Tipagem Estrita:** Schemas versionados e validados nas fronteiras (ex: Pydantic, TypeScript estrito, OpenAPI), separando claramente domínio, transporte e infraestrutura.
4. **Resiliência e Observabilidade:** Timeouts explícitos em toda chamada de rede, retries controlados para falhas transitórias, logs estruturados sem vazamento de segredos e limpeza de recursos em `finally`.
5. **Testes Automatizados e Diff Mínimo:** Alterações focadas no escopo da tarefa, acompanhadas de testes reais (positivos, negativos e casos de borda) e execução dos linters/type-checkers da stack.
