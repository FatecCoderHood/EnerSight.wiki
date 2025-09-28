# Rastreabilidade de Requisitos

---

## 1. Introdução

Este documento descreve a função **Rastreabilidade de Requisitos** dentro do ambiente DevOps da **Equipe Neo Horizon**.

O objetivo é detalhar o processo de rastreabilidade no projeto, assegurando que requisitos funcionais, não funcionais, técnicos e de negócio sejam acompanhados desde sua definição até a validação.

No contexto DevOps, a rastreabilidade conecta backlog, código, testes e monitoramento em produção, permitindo acompanhamento contínuo das entregas.

**Critérios de sucesso:**

- Cada requisito deve possuir identificação única.
- Estar ligado a artefatos do ciclo de vida (issue, commit, PR, teste, entrega, monitoramento).
- Ser validado continuamente durante o processo de desenvolvimento e operação.

---

## 2. Processo de Rastreabilidade de Requisitos

### 2.1 Levantamento e Priorização dos Requisitos

O processo inicia-se pelo levantamento dos **Requisitos Funcionais e Não Funcionais**, que descrevem as necessidades detalhadas do sistema.

Esses requisitos são:

- **Validados e priorizados** pelo Product Owner, garantindo foco nas funcionalidades de maior valor.
- **Documentados** em repositório próprio, detalhando a descrição do requisito, stakeholders impactados e justificativas de negócio.

🔗 Documento público: [Especificação de Requisitos](https://quantumbitbr.github.io/API_5SEM/#/)

---

### 2.2 Conversão de Requisitos em Itens de Backlog

Após validados, os requisitos são **convertidos em User Stories**, que descrevem a necessidade sob a ótica do usuário final.

- Cada **Requisito → User Story → Task** é vinculado, garantindo rastreabilidade completa desde a necessidade até a implementação.
- Essa abordagem mantém a rastreabilidade **vertical** (do requisito ao código) e **horizontal** (entre histórias relacionadas).

**Exemplo (trecho do backlog atual):**

| ID   | Prioridade | User Story | Sprint | Requisitos Relacionados |
|------|------------|------------|--------|--------------------------|
| US01 | Alta       | Como Gerente de Projeto, desejo visualizar todas as métricas em cards. | 1 | RF04 |
| US05 | Média      | Como Gerente de Projeto, desejo visualizar horas utilizadas por desenvolvedor. | 2 | RF02 |
| US08 | Baixa      | Como usuário, desejo realizar autenticação com usuário e senha. | 3 | RF06 |

---

### 2.3 Gestão no GitHub Kanban e Zube

A gestão do processo de desenvolvimento é feita em duas camadas:

**GitHub Projects (Kanban):**

- Cada **User Story** está associada a um ou mais requisitos.
- Cada User Story possui **Issues**, que seguem a nomenclatura:  
  `[US01] Criar wireframes das telas principais do sistema`
- **Board Kanban** com colunas representando o fluxo do trabalho:
  - **Backlog:** Issues futuras, não pertencentes à Sprint vigente.
  - **To Do:** Issues da Sprint vigente, ainda não iniciadas.
  - **In Progress:** Issues da Sprint vigente em desenvolvimento.
  - **In Review:** Issues da Sprint vigente em revisão pelo time.
  - **Done (Sprint):** Issues da Sprint vigente revisadas e aprovadas.
  - **Done (All):** Issues revisadas e aprovadas do projeto todo.

**Zube:**

- Integrado ao GitHub, espelha automaticamente o estado das issues.
- Permite acompanhamento de métricas, burndown charts e evolução do backlog sem manipulação manual.

---

### 2.4 Integração com GitHub (Código e Versionamento)

- **Branches e commits** são nomeados com os IDs das issues:  
  Ex.: `feat/issue-23-visualizar-horas`
- **Pull Requests** vinculam alterações à issue original, garantindo rastreabilidade direta entre código e requisito.

---

### 2.5 Garantia de Rastreabilidade e Ciclicidade

O processo garante:

- **Rastreabilidade ponta a ponta:** Requisito → User Story → Task → Código.
- **Validação contínua:** conferência via testes, code review e monitoramento em produção.
- **Auditoria:** histórico completo de mudanças, justificativas e responsáveis.
- **Ciclicidade:** feedback do monitoramento em produção alimenta novas User Stories ou ajustes nos requisitos existentes.

