# Template de Documentação – Processo | Equipe Neo Horizon

## Introdução

  Este documento descreve a função **BD - Banco de Dados** dentro da Dimensão de Processo da **Equipe Neo Horizon**.

---

## 1. Dimensão: **Processo**

### 1.1 Fluxo de Trabalho

* **Descrição:**
  O fluxo de trabalho da função de Database envolve o controle de versões do banco de dados por meio do Liquibase, integrado ao pipeline CI/CD via Maven, garantindo que todas as alterações estruturais sejam registradas, rastreadas e aplicadas de forma padronizada. 

---

### 1.2 Tecnologias

* **Descrição:**
  As tecnologias utilizadas incluem PostgreSQL para armazenamento dos dados, Liquibase para versionamento do schema e Maven para execução automatizada das migrações. 

* **Finalidade:**
  O Github Actions permite a criação de fluxos já integrados com as features que usamos no próprio Github durante o desenvolvimento do projeto.

* **Justificativa:**
  O Liquibase foi escolhido por oferecer versionamento granular, suporte nativo ao PostgreSQL e integração direta com Maven, permitindo rastreabilidade completa. Todas as ferramentas foram selecionadas por sua estabilidade, compatibilidade com CI/CD e alinhamento com práticas modernas de DevOps.

* **Critérios de aceite:**

  * Ferramentas padronizadas e homologadas pela equipe.
  * Integrações estáveis e documentadas.

---

### 1.3 Implementação

* **Descrição:**
  As entregas são realizadas por meio de changelogs YAML versionados no projeto, executados automaticamente pelo Maven durante o pipeline CI/CD, garantindo que cada migração seja validada, rastreável e aplicada de forma padronizada. As versões do banco são controladas pelo Liquibase e documentadas junto às versões do DER e DDL do Data Warehouse.

* **Critérios de aceite:**

  * Entregas concluídas conforme os requisitos estabelecidos.
  * Validação de funcionamento e conformidade realizada.
  * Disponibilização documentada e rastreável.

---

### 1.4 Testes

* **Descrição:**
  Os testes aplicados incluem validação de migrações do Liquibase em ambiente controlado, testes de consistência estrutural e verificação de integridade após atualizações, garantindo que cada alteração de schema não comprometa o funcionamento do sistema ou do Data Warehouse.