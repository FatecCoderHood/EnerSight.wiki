# Template de Documentação – Processo | Equipe Neo Horizon

## Introdução

Este documento descreve a função **CI - Conitnuous Integratrion** dentro da Dimensão de Processo da **Equipe Neo Horizon**.

---

## 1. Dimensão: **Processo**

### 1.1 Fluxo de Trabalho

* **Descrição:**
  Para o processo de CI da Equipe Neo Horizon, existem essencialmente 3 fluxos de trabalhos. Um para validação de compilação e testes a todo push, independente da branch. Um que também realiza o deploy ao abrir PRs, e for fim um fluxo de integração com o SonarQube. 

---

### 1.2 Tecnologias

* **Descrição:**
  Para a implementação do CI, foi utilizado apenas o GIthub Actions

* **Finalidade:**
  O Github Actions permite a criação de fluxos já integrados com as features que usamos no próprio Github durante o desenvolvimento do projeto.

* **Justificativa:**
  Foi escolhido o Github Actions para o processo inteiro de CI da equipe pois nosso time já tinha experiência com a tecnologia ao implementar a integração com o SonarQube, requisito da matéria de Laboratório de Desenvolvimento de Banco de Dados V

* **Critérios de aceite:**

  * Passos de CI executados e validados corretamente

---

### 1.3 Implementação

* **Descrição:**
  Descrever como as entregas são disponibilizadas e validadas dentro do ambiente da equipe, garantindo que estejam prontas para uso e alinhadas aos padrões definidos.

* **Critérios de aceite:**

  * Garantir que ao abrir alguma PR, todos os testes da branch estejam finalizados
  * Não subir para a branch main código quebrado ou código que foi testado, neste caso deve-se utilizar de branches intermediárias.
  * Disponibilização documentada e rastreável.

---