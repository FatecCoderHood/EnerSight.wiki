# Rastreabilidade de Requisitos

---

## 1. Introdução

Este documento descreve a função **Rastreabilidade de Requisitos** dentro do ambiente DevOps da **Equipe CoderHood**.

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

---

### 2.2 Conversão de Requisitos em Itens de Backlog

Após validados, os requisitos são **convertidos em User Stories**, que descrevem a necessidade sob a ótica do usuário final.

- Cada requisito recebe um ID único no padrão `ES-RF-001`, em que `ES` identifica o produto EnerSight, `RF` indica um requisito funcional (`RNF` para requisito não funcional) e os números identificam o requisito.
- Os requisitos podem ser acessados pelo cliente pelo link no repositório de documentação: https://github.com/FatecCoderHood/EnerSight/tree/release/docs
- Cada **Requisito → User Story → Task** é vinculado, garantindo rastreabilidade completa desde a necessidade até a implementação.
- Essa abordagem mantém a rastreabilidade **vertical** (do requisito ao código) e **horizontal** (entre histórias relacionadas).

<h2 id="requisitos-funcionais">Requisitos Funcionais (RFs)</h2>

| ID | Requisito | Descrição | User Stories Relacionadas |
|---|---|---|---|
| `ES-RF-001` | Painel de Carga de Trabalho Individual | O sistema deve exibir para o usuário logado uma visão de todos os cards atribuídos a ele, agrupados por projeto. O usuário deve ser capaz de ver a quantidade de cards em cada status, facilitando o acompanhamento do seu progresso pessoal em cada projeto. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-001) |
| `ES-RF-002` | Relatório de Desempenho do Time | O sistema deverá permitir que um Líder de Equipe visualize a carga de trabalho de seu time. O relatório deverá exibir o número de cards atribuídos a cada membro e a quantidade de horas utilizadas por eles, com a possibilidade de filtrar por projeto. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-002) |
| `ES-RF-003` | Painel de Visão Geral do Projeto e Custos | O sistema deverá exibir para usuários com nível de acesso de "Gerente de Projeto" um painel com a quantidade total de cards por status para um projeto selecionado. O sistema também deverá exibir o tempo médio de ciclo (tempo entre criação e finalização) para as tarefas do projeto, além dos custos do projeto. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-003) |
| `ES-RF-004` | Relatório de Atividades por Período | O sistema deverá apresentar um relatório consolidado que exibe a quantidade de cards criados, movidos ou concluídos em períodos pré-definidos (dia, semana, mês ou ano). A visualização deverá permitir a quebra das atividades por desenvolvedor e por projeto. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-004) |
| `ES-RF-005` | Identificação de Bugs e Retrabalhos | O sistema deverá identificar e contabilizar a quantidade de cards do tipo "bug". Um relatório com o total de bugs por projeto e por desenvolvedor deverá ser visível para gestores. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-005) |
| `ES-RF-006` | Sistema de Controle de Acesso | O sistema deverá implementar três níveis de permissão (Membro de Equipe, Líder de Equipe e Gerente de Projeto) que limitam a visualização dos dados. As permissões deverão ser aplicadas em todos os painéis e relatórios, garantindo que cada usuário visualize apenas as informações pertinentes às suas responsabilidades e aos projetos que ele gerencia. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-006) |
| `ES-RF-007` | Relatório de Horas por Módulo | O sistema deverá disponibilizar um relatório que apresente a quantidade de horas registradas nos módulos Épico, Produto e Entregável. O objetivo é permitir que o usuário tenha acesso a essas informações de forma clara e organizada, apoiando a análise de esforço e acompanhamento do progresso dos projetos. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-007) |

<h2 id="requisitos-nao-funcionais">Requisitos Não Funcionais (RFs)</h2>

| ID | Requisito | Descrição | User Stories Relacionadas |
|---|---|---|---|
| `ES-RNF-001` | Documentação Técnica | A API desenvolvida para se conectar com o Jira deverá ser documentada de forma clara, utilizando ferramentas padrão da indústria, como o Swagger. A documentação deve incluir os endpoints, métodos, parâmetros e exemplos de requisições. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-001) |
| `ES-RNF-002` | Usabilidade | A interface do usuário deve ser intuitiva e limpa, garantindo uma boa experiência de uso para todos os perfis (Membro de Equipe, Líder e Gerente). | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-002) |
| `ES-RNF-003` | Modelagem do Banco de Dados | O sistema deverá contar com uma modelagem de banco de dados relacional otimizada, garantindo integridade referencial, desempenho nas consultas e escalabilidade. A modelagem deverá considerar normalização, chaves estrangeiras, índices e histórico de movimentações dos cards para o cálculo de indicadores como tempo de execução e retrabalho. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-003) |

---

### 2.3 Gestão no GitHub Kanban e Zube

A gestão do processo de desenvolvimento é feita em duas camadas:

**GitHub Projects (Kanban):**

- Cada **User Story** está associada a um ou mais requisitos.
- Cada User Story possui **Issues**, que seguem a nomenclatura:  
  `[ES-US-001] Criar wireframes das telas principais do sistema`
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

### 2.4. Padrões de Commit

### Estrutura do Commit

O padrão segue a estrutura: `<tipo>(#ID-DA-ISSUE): <Mensagem>`

**Exemplo simples**
```plaintext
<tipo>(#id-da-issue): Adiciona classe de exemplo
```

**Exemplo completo**
```plaintext
<tipo>(#id-da-issue): Adiciona classe de exemplo
- Adiciona método x para ação y
- Adiciona método y para ação x
```

---

### 2.5 Diretrizes de Commit

- Use **linguagem no imperativo** no cabeçalho do *commit* (ex: "**Adiciona**", "**Corrige**").
- Associe o *commit* a uma *issue* existente **(#id)**.
- Faça **commits atômicos** (uma única alteração ou propósito por commit).
- Escreva a mensagem de commit em **Português Brasileiro**.
- **Corpo do Commit (Opcional):** Use-o para detalhar o **contexto** e o **porquê** da alteração.

#### Tipos de Commit Aceitáveis (*Conventional Commits*)

| Tipo       | Descrição                                             |
|:-----------|:-----------------------------------------------------|
| `feat`     | Nova funcionalidade.                                 |
| `fix`      | Correção de bug.                                     | 
| `docs`     | Alterações na documentação.                          |
| `refactor` | Refatoração de código sem mudança de comportamento.  |
| `style`    | Estilo/formatação de código.                         |
| `test`     | Adição ou alteração de testes.                       |
| `chore`    | Configuração/manutenção de builds ou ferramentas.    |
| `cleanup`  | Remoção de código comentado/não utilizado.           |
| `remove`   | Exclusão de arquivos ou funcionalidades.             |
| `ci`       | Alterações em configurações de Integração Contínua.  |

---

### 2.6 Nomeclatura de Branches

Padronizar a nomenclatura das branches visa a consistência e rastreabilidade.

| Tipo         | Uso                                       |
|:-------------|:------------------------------------------|
| `feat/`      | Desenvolvimento de novas funcionalidades. |
| `bugfix/`    | Correções de bugs de rotina.              |
| `hotfix/`    | Correções urgentes (branch principal).    |
| `refactor/`  | Refatoração de código.                    |

**Estrutura padrão:**
```plaintext
<tipo>/(#ID-DA-ISSUE)-titulo-da-issue
```
---

## 3 Garantia de Rastreabilidade e Ciclicidade

O processo garante:

- **Rastreabilidade ponta a ponta:** Requisito → User Story → Task → Código.
- **Auditoria:** histórico completo de mudanças, justificativas e responsáveis.
- **Ciclicidade:** feedback do monitoramento em produção alimenta novas User Stories ou ajustes nos requisitos existentes.
