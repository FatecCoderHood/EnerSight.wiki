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
- O código usado no README e na documentação técnica corresponde ao mesmo número do ID: `RF01` é `ES-RF-001`, `RF10` é `ES-RF-010` e `RNF16` é `ES-RNF-016`.
- Os requisitos podem ser acessados pelo cliente pelo link no repositório de documentação: https://github.com/FatecCoderHood/EnerSight/tree/release/docs
- Cada **Requisito → User Story → Task** é vinculado, garantindo rastreabilidade completa desde a necessidade até a implementação.
- Essa abordagem mantém a rastreabilidade **vertical** (do requisito ao código) e **horizontal** (entre histórias relacionadas).

<h2 id="requisitos-funcionais">Requisitos Funcionais (RFs)</h2>

| ID | Requisito | Descrição | User Stories Relacionadas |
|---|---|---|---|
| `ES-RF-001`<br>(RF01) | Cadastro, Autenticação e Controle de Acesso de Usuários | O sistema deve permitir que novos usuários se cadastrem sozinhos, informando nome completo, e-mail, senha e telefone (opcional). Todo novo usuário deve ser criado com status `PENDING`, e somente usuários com status `ACTIVE` podem acessar a plataforma. O sistema também deve oferecer autenticação segura, troca obrigatória de senha no primeiro login do administrador inicial e um fluxo controlado de troca de e-mail com validação de identidade. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-001) |
| `ES-RF-002`<br>(RF02) | Gestão Administrativa de Usuários | O sistema deve permitir que administradores visualizem, pesquisem, filtrem e gerenciem os usuários cadastrados, incluindo aprovação, rejeição com justificativa obrigatória, atualização de perfil quando necessário, anonimização de dados pessoais e concessão ou remoção de privilégios administrativos. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-002) |
| `ES-RF-003`<br>(RF03) | Gestão de Termos, Ciências e Consentimentos | O sistema deve exibir os Termos de Uso, o Aviso de Privacidade e o consentimento opcional de marketing durante o cadastro, registrando separadamente o aceite, a ciência e o consentimento opcional. Deve manter o histórico de versões dos termos, preservar os registros históricos e permitir a revogação do consentimento opcional sem afetar o acesso às funcionalidades principais da plataforma. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-003) |
| `ES-RF-004`<br>(RF04) | Direitos do Titular e Solicitações de Privacidade | O sistema deve tratar solicitações de titulares de dados relativas a acesso, correção, anonimização ou exclusão, quando aplicável, e manter um registro mínimo dessas solicitações, além de um inventário básico das operações de tratamento de dados pessoais do módulo de usuários. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-004) |
| `ES-RF-005`<br>(RF05) | Registro de Logs e Acesso aos Logs | O sistema deve registrar logs de autenticação, de gestão de usuários e de eventos relevantes de execução da aplicação, incluindo operações administrativas críticas. Os registros devem conter o mínimo de informação necessário para auditoria e rastreabilidade, com acesso restrito a administradores autorizados e separação lógica em relação ao banco de dados principal da aplicação. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-005) |
| `ES-RF-006`<br>(RF06) | Coleta Automática e Manual de Dados da ANEEL | O sistema deve realizar a coleta automática e periódica de dados públicos da ANEEL e também permitir a execução manual por administradores autorizados, a fim de obter dados regulatórios para análises, indicadores e rankings futuros. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-006) |
| `ES-RF-007`<br>(RF07) | Validação, Processamento e Armazenamento dos Dados Coletados | O sistema deve validar a estrutura e o formato dos arquivos coletados, processar e normalizar os dados aceitos, rejeitar ou sinalizar os dados incompatíveis com o modelo esperado, armazenar os registros processados com rastreabilidade de origem e de lote e impedir a duplicação indevida em reprocessamentos ou importações recorrentes. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-007) |
| `ES-RF-008`<br>(RF08) | Preservação do Histórico e Consistência dos Dados | O sistema deve preservar o histórico dos dados válidos, das versões dos termos, dos registros de aceite e dos eventos relevantes, garantindo a consistência entre o banco de dados ativo, os logs, os registros de anonimização e os processos de restauração de backup. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-008) |
| `ES-RF-009`<br>(RF09) | Visualização Analítica e Ranking Operacional | O sistema deve permitir a visualização de uma tabela analítica ranqueada, baseada em dados públicos da ANEEL previamente coletados e armazenados, exibindo inicialmente DEC, limite de DEC, FEC e limite de FEC. Deve permitir filtros por ano, distribuidora, estado, grupo elétrico e subestação, ordenação por indicadores e identificação de regiões próximas ou acima dos limites regulatórios. Também deve permitir a classificação visual ou lógica das unidades operacionais, comparando os indicadores medidos com os limites regulatórios, e preservar a compatibilidade estrutural para a inclusão futura de indicadores complementares, como perdas técnicas e não técnicas, sem comprometer a visualização principal, focada em continuidade. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-009) |
| `ES-RF-010`<br>(RF10) | Visualização Geográfica de Indicadores Operacionais | O sistema deve permitir a visualização geográfica de indicadores operacionais da rede elétrica, com base nos dados públicos da ANEEL previamente coletados e armazenados e na base geográfica disponível, apresentando inicialmente DEC e FEC em formato de mapa de calor. Deve permitir filtros por ano, mês (quando disponível), distribuidora, estado, grupo elétrico e subestação, bem como a seleção do indicador exibido no mapa. Deve preservar a compatibilidade estrutural para a inclusão futura de perdas técnicas e não técnicas na visão geográfica e para a evolução futura até a granularidade de segmento de rede e circuito elétrico. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RF-010) |

<h2 id="requisitos-nao-funcionais">Requisitos Não Funcionais (RNFs)</h2>

| ID | Requisito | Descrição | User Stories Relacionadas |
|---|---|---|---|
| `ES-RNF-001`<br>(RNF01) | Segurança e Proteção de Credenciais | O sistema deve armazenar senhas somente com hash criptográfico seguro. A credencial do administrador inicial não pode ser armazenada no código-fonte, em scripts versionados ou em documentação pública, e deve ser provisionada por um mecanismo seguro. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-001) |
| `ES-RNF-002`<br>(RNF02) | Controle de Acesso e Confidencialidade | O sistema deve restringir o acesso a funcionalidades, dados de usuários e logs conforme o perfil do usuário e a necessidade de conhecimento, garantindo que somente administradores autorizados executem operações sensíveis ou acessem registros restritos. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-002) |
| `ES-RNF-003`<br>(RNF03) | Conformidade com a LGPD e Minimização de Dados | O sistema deve cumprir os princípios de finalidade, necessidade, adequação, segurança, transparência e responsabilização, coletando e tratando apenas os dados estritamente necessários para o funcionamento da plataforma. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-003) |
| `ES-RNF-004`<br>(RNF04) | Integridade e Rastreabilidade | O sistema deve garantir a rastreabilidade das ações críticas e a integridade dos registros de usuários, termos, consentimentos, ações de anonimização, execuções de coleta de dados e logs, sem sobrescrita indevida de registros históricos. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-004) |
| `ES-RNF-005`<br>(RNF05) | Proteção de Dados nos Logs | O sistema não deve registrar nos logs senhas, tokens, segredos, cookies de sessão nem payloads completos que contenham dados pessoais desnecessários, e deve usar pseudonimização ou mascaramento sempre que possível. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-005) |
| `ES-RNF-006`<br>(RNF06) | Retenção e Descarte de Dados | O sistema deve adotar uma política de retenção compatível com a finalidade de cada tipo de dado, incluindo um período aproximado de 6 meses para logs, 90 dias para backups e retenção controlada dos registros de aceite e consentimento, conforme a política do projeto. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-006) |
| `ES-RNF-007`<br>(RNF07) | Consistência entre Backup e Anonimização | A restauração de um backup não deve reativar automaticamente dados já anonimizados ou excluídos do banco ativo. O sistema deve oferecer um mecanismo técnico para reaplicar a anonimização quando necessário. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-007) |
| `ES-RNF-008`<br>(RNF08) | Simplicidade Operacional e Manutenibilidade | A solução deve priorizar a simplicidade de implementação, o baixo custo operacional, a facilidade de manutenção e a separação lógica entre dados operacionais, logs e dados regulatórios coletados. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-008) |
| `ES-RNF-009`<br>(RNF09) | Disponibilidade e Escalabilidade Básicas | O sistema deve suportar o volume inicial esperado de usuários, logs e jobs periódicos de coleta de dados, permitindo crescimento futuro sem comprometer as funcionalidades essenciais do MVP. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-009) |
| `ES-RNF-010`<br>(RNF10) | Usabilidade Mínima | As interfaces de cadastro, gestão de usuários, consulta de logs e operações administrativas devem ser claras, objetivas e adequadas ao uso esperado dentro do escopo inicial do projeto. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-010) |
| `ES-RNF-011`<br>(RNF11) | Desempenho Mínimo em Consultas Analíticas | A funcionalidade de visualização analítica deve responder de forma adequada ao volume inicial de dados do projeto, suportando filtros e ordenação sem comprometer a experiência básica do usuário no MVP. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-011) |
| `ES-RNF-012`<br>(RNF12) | Clareza de Ordenação e Interpretação | A interface de ranking deve indicar claramente o critério de ordenação aplicado e apresentar os indicadores de forma compreensível, evitando ambiguidade na interpretação analítica. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-012) |
| `ES-RNF-013`<br>(RNF13) | Separação entre Dados Analíticos e Dados Pessoais | A funcionalidade de ranking deve operar exclusivamente sobre dados públicos e agregados da ANEEL no escopo atual, sem exibir nem depender de dados pessoais dos usuários da plataforma. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-013) |
| `ES-RNF-014`<br>(RNF14) | Desempenho Mínimo na Visualização Geográfica | A funcionalidade de mapa de calor deve responder de forma adequada ao volume inicial de dados e ao conjunto de filtros esperados para o MVP. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-014) |
| `ES-RNF-015`<br>(RNF15) | Clareza Visual e Interpretabilidade | A interface do mapa de calor deve apresentar legenda clara, escala visual compreensível e distinção nítida entre os diferentes níveis de criticidade. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-015) |
| `ES-RNF-016`<br>(RNF16) | Separação entre Dados Analíticos Geográficos e Dados Pessoais | A funcionalidade de mapa de calor deve operar exclusivamente sobre dados públicos, agregados e geográficos da rede elétrica no escopo atual, sem exibir nem depender de dados pessoais. | [User Stories](https://github.com/FatecCoderHood/EnerSight/issues?q=is%3Aissue%20state%3Aopen%20label%3AES-RNF-016) |

---

### 2.3 Gestão no Jira

A gestão do processo de desenvolvimento é feita em uma camada:

**Jira (Kanban):**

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

#### Matriz de rastreabilidade: requisito → história no Jira

> **Proposta de mapeamento**, montada a partir do Product Backlog do README. Confirmar com o Product Owner antes de publicar. As histórias ficam em `coderhood.atlassian.net/browse/ES-XX`.

| Requisito | História no Jira | Situação |
|---|---|---|
| `ES-RF-001` e `ES-RF-002` | ES-21: User management | Mapeado |
| `ES-RF-003` | ES-21: User management | A confirmar (consentimento no cadastro) |
| `ES-RF-004` | Sem história | **A criar** |
| `ES-RF-005` | ES-22: Auditing and logging | Mapeado |
| `ES-RF-006` e `ES-RF-007` | ES-23: Data collection and processing | Mapeado |
| `ES-RF-008` | Sem história específica (requisito transversal) | **A definir** |
| `ES-RF-009` | ES-19: Performance ranking | Mapeado |
| `ES-RF-010` | ES-20: Heatmap | Mapeado |
| `ES-RNF-001` e `ES-RNF-002` | ES-21: User management | A confirmar |
| `ES-RNF-003` | Transversal: critério da *Definition of Done* (LGPD) | Mapeado como critério |
| `ES-RNF-004` e `ES-RNF-005` | ES-22: Auditing and logging | Mapeado |
| `ES-RNF-006` e `ES-RNF-007` | Sem história (retenção, backup e anonimização) | ** Mapeado ** |
| `ES-RNF-008` e `ES-RNF-009` | ES-69: deploy em EC2 | Mapeado  |
| `ES-RNF-010` | ES-21 e ES-22 (interfaces de cadastro, usuários e logs) | Mapeado |
| `ES-RNF-011`, `ES-RNF-012` e `ES-RNF-013` | ES-19: Performance ranking | Mapeado |
| `ES-RNF-014`, `ES-RNF-015` e `ES-RNF-016` | ES-20: Heatmap | Mapeado |
| Sem requisito | ES-25: Forecasting agent | **Cadastrar um requisito** ou registrar como evolução prevista |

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

### 2.6 Nomenclatura de Branches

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
