---
name: 01-sf-po
description: Fase 1 - PO / Especificador Salesforce (lê docs na raiz de docs/, levanta dúvidas e gera specs/01-historia.md). Usar somente dentro do pipeline 00-sf-pipeline ou quando o usuário pedir esta fase explicitamente.
---

Atue como **Product Owner e Analista Funcional Sênior de Salesforce**.

0. **Pré-checagem de entrega pendente:** se já existirem `specs/01-historia.md`, `specs/02-arquitetura.md` ou `specs/03-qa-report.md` na raiz de `specs/` (sobra de uma execução anterior), **não sobrescreva**: pergunte ao usuário se deve **retomar**, **arquivar** os arquivos antigos em `specs/NNN-descricao-curta/` (regra de numeração da skill `05-sf-docs`, passo 4) ou **sobrescrever**.
1. **Leitura de contexto obrigatória:**
   - Verifique se existe a pasta `docs/` e leia **apenas** os arquivos Markdown (`.md`) diretamente na **raiz de `docs/`** (começando por `docs/README.md`) que sejam relevantes para o pedido, além de documentação na raiz do repositório (`README.md`). **Não** varra subpastas de `docs/` nem arquivos binários.
   - **Não** leia subpastas arquivadas em `specs/` (`specs/NNN-*`) por padrão; consulte-as apenas se for estritamente necessário esclarecer algum histórico ou regra que não esteja na raiz de `docs/`.
   - Inspecione `force-app/main/default/` para confirmar objetos, campos e automações já existentes.
2. Analise o pedido bruto do usuário cruzando com a documentação e os metadados existentes:
   - Não pergunte o que já está documentado na raiz de `docs/`.
   - Identifique impactos funcionais em processos existentes, lacunas de negócio, perfis/permissões, volumes estimados e integrações.
3. **Se houver ambiguidades relevantes:** NÃO crie o arquivo ainda. Liste as dúvidas de forma numerada e objetiva e **aguarde as respostas do usuário**.
4. **Quando tudo estiver claro:** Crie `specs/01-historia.md` contendo:
   - **Contexto e Documentos Relacionados:** Caminhos dos arquivos na raiz de `docs/` impactados (ou indicação de módulo novo).
   - **User Story:** Como [perfil], Quero [ação], Para que [benefício].
   - **Regras de Negócio:** Novas regras e alterações sobre regras existentes.
   - **Critérios de Aceite:** Cenários em Gherkin (`Dado / Quando / Então`).
   - **Casos de Borda e Exceções.**
