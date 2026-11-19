# Documentação – Processo | Equipe CoderHood

## Introdução

Este documento descreve a função **Deploy e Infraestrutura (Cloud)** dentro da Dimensão de Processo da **Equipe CoderHood**, no projeto **EnerSight**.

A função cobre como o código sai do repositório `6_back` e chega ao ambiente de execução na **AWS (EC2)**, qual é o desenho de infraestrutura previsto para o crescimento de **300 para 10.000 e 20.000 usuários**, e por que foram escolhidos **AWS EC2** e **Jira**.

> **Como ler este documento:** itens marcados com **[A CONFIRMAR]** não puderam ser verificados no código (o conteúdo do arquivo de deploy do PR ES-66, do compose e dos secrets não foi inspecionado). Complete-os antes de publicar.

**Fontes:** README e `pom.xml` do projeto, estrutura de pastas e histórico de PRs do repositório `6_back`, comparativo de preços do Cloud Aggregator (câmbio USD/BRL 4,8956, atualizado em 13/05/2026) e páginas públicas de preço do Jira e da Hostinger. Última revisão: 19/11/2026.

---

## 1. Dimensão: **Processo**

### 1.1 Fluxo de Trabalho

* **Descrição:**
  O fluxo parte de uma tarefa no Jira e termina em produção na AWS. As etapas abaixo seguem o padrão de branches e commits já definido no README.

  1. **Tarefa no Jira.** Cada história tem uma chave `ES-XX` (ex.: ES-66) e só entra na sprint se cumprir a *Definition of Ready*.
  2. **Branch de feature.** Criada a partir de `develop`, com o nome `ES-XX/descricao-em-minusculas` (ex.: `ES-66/deploy-ec2-aws`).
  3. **Commits.** Padrão `ES-XX tipo: descrição` (ex.: `ES-66 ci: add deploy workflow`).
  4. **Pull Request para `develop`.** Roda o CI e a análise do SonarQube Cloud. O merge exige **duas aprovações** e *Quality Gate* aprovado.
  5. **Validação em `develop`** (ambiente de staging/testes).
  6. **Release ao fim da sprint.** O que estiver estável vai para a branch `release`, que representa a versão de produção. Item instável não entra: faz-se *release* parcial ou adia-se.
  7. **Deploy em EC2.** O arquivo de deploy foi adicionado no PR #33 (ES-66, mergeado em 09/11/2026). **[A CONFIRMAR: o que dispara o deploy (push em `release`? manual?), como o workflow acessa o servidor e qual é o passo a passo executado.]**
  8. **Verificação pós-deploy** e registro no Jira.
  9. **Hotfix.** Criado a partir de `release`, corrigido e mesclado em `release` e `develop`.

```mermaid
flowchart LR
    A[Jira: ES-XX] --> B[feature/ES-XX]
    B --> C[PR para develop<br/>CI + Sonar + 2 aprovações]
    C --> D[develop<br/>staging]
    D --> E[release<br/>fim da sprint]
    E --> F[Deploy em EC2]
    F --> G[Verificação<br/>pós-deploy]
    H[hotfix/*] --> E
    H --> D
```

* **Arquitetura de execução (estado atual, conforme o repositório):**

  | Módulo | Função |
  |---|---|
  | `enersight-api` | API Spring Boot (Java, JPA, Flyway, Spring Security com JWT) |
  | `enersight-worker` | Coleta e processamento dos dados públicos da ANEEL (RF06 e RF07) |
  | `enersight-temporal-series` | Série temporal e previsão (ES-25); o nome e o notebook Prophet na raiz indicam esse papel **[A CONFIRMAR]** |
  | `docker/` | Arquivos de contêiner |
  | `.github/` | Workflows de CI e deploy |

---

### 1.2 Tecnologias

* **Descrição:**

  | Tecnologia | Uso |
  |---|---|
  | **AWS EC2** | Hospedagem da aplicação (computação) |
  | **Docker** | Empacotamento dos módulos |
  | **GitHub + GitHub Actions** | Repositório, PRs, CI e deploy |
  | **SonarQube Cloud + JaCoCo** | Qualidade de código e cobertura |
  | **Jira** (`coderhood.atlassian.net`) | Backlog, sprints, burndown, roadmap |
  | **PostgreSQL + Flyway** | Banco de dados e versionamento do esquema |
  | **Spring Security + JWT** | Autenticação sem estado (stateless) |

  **Evolução prevista (arquitetura alvo para crescimento):** Application Load Balancer, EC2 Auto Scaling Group, RDS PostgreSQL (Multi-AZ e réplica de leitura), S3 (arquivos brutos e backups), Secrets Manager e IAM Roles, CloudWatch (logs e alarmes), AWS Budgets.

* **Finalidade:**

  * **EC2:** executar API, worker e série temporal com controle de JVM e Docker, e permitir escalar horizontalmente.
  * **Auto Scaling + Load Balancer:** adicionar e remover instâncias conforme a demanda.
  * **RDS:** banco gerenciado com backup automático, Multi-AZ e réplicas de leitura (separa leitura analítica da escrita).
  * **S3 e Secrets Manager:** guardar arquivos brutos por lote (RF07) e manter credenciais fora do código (RNF01).
  * **CloudWatch:** logs separados do banco principal (RF05) e alarmes.
  * **Jira:** rastrear requisitos, tarefas, branches, PRs e entregas.

* **Justificativa:**

  **Por que AWS EC2**

  * **A aplicação já é escalável por desenho.** A autenticação é stateless (JWT), então qualquer instância atende qualquer requisição, o que permite Auto Scaling atrás de um Load Balancer sem reescrever código.
  * **Os módulos já são separados e containerizados** (API, worker, série temporal), e podem escalar de forma independente.
  * **A dor do cliente exige escalabilidade.** O produto concentra dados dispersos da ANEEL e responde a consultas analíticas (ranking e mapa de calor). A coleta em lote gera picos de CPU e I/O que competem com as consultas; o histórico, os logs e os backups só crescem (RNF06: 6 meses de logs e 90 dias de backup); e o agente de previsão (ES-25) adiciona carga nova. O RNF09 exige crescimento sem comprometer o MVP.
  * **EC2 e não apenas serverless:** a coleta e o processamento de arquivos grandes são tarefas longas, e funções Lambda têm limite de 15 minutos por execução.
  * **Região São Paulo (sa-east-1):** dados no Brasil, relevante para latência e LGPD (RNF03).
  * **Trabalho já feito:** o deploy em EC2 (PR ES-66) e o CI com SonarQube já estão mergeados.
  * **Custo inicial controlável (RNF08):** pode começar com uma EC2 e um RDS pequenos, ativando a arquitetura completa só quando a demanda justificar.
  * **Honestidade sobre preço:** no preço de lista, a AWS é a 6ª mais barata entre 7 provedores comparados, acima de Hostinger, Cloudflare, Oracle, DigitalOcean e Google Cloud. O argumento a favor é o que a diferença compra: Auto Scaling, Multi-AZ, backup gerenciado, auditoria e gestão de segredos.

  **Por que Jira**

  * O processo já é construído em torno dele: histórias ES-19 a ES-25, branches e commits com a chave da tarefa, sprints com meta e capacidade, burndown, roadmap, *Definition of Ready* e *Definition of Done*.
  * A integração Jira com GitHub exibe branches, commits e PRs dentro da tarefa pela chave.
  * A rastreabilidade entre requisito, tarefa, PR e entrega reforça a auditabilidade exigida pelo projeto (RNF03 e RNF04).
  * Com o crescimento (10.000 a 20.000 usuários), o Jira Service Management, da mesma família, atende chamados, incidentes e solicitações de LGPD (RF04).

  **Projeção de custo mensal da infraestrutura (estimativa)**

  Premissas: 5% de usuários simultâneos; 1 instância EC2 "Medium" atende cerca de 150 simultâneos (a validar com teste de carga); uma instância de reserva (N+1) a partir de 10.000 usuários; banco escalado em 1, 2 e 4 unidades "Small"; armazenamento de 100, 500 e 1.000 GB. Não inclui tráfego de saída, Load Balancer, NAT, suporte pago nem impostos. Os preços da fonte usam a região mais barata de cada provedor; a região São Paulo costuma custar mais.

  | Cenário | Instâncias EC2 | AWS (R$/mês) | Hostinger (R$/mês) |
  |---|---|---|---|
  | 300 usuários | 1 | 247 | 122 |
  | 10.000 usuários | 5 | 828 | 417 |
  | 20.000 usuários | 8 | 1.456 | 734 |

  **Alternativa avaliada: migrar para a Hostinger**

  * A VPS da Hostinger é não gerenciada, com datacenter no Brasil. Auto Scaling, banco gerenciado, backup, segredos, logs e balanceamento passam a ser responsabilidade da equipe, e uma VPS única é ponto único de falha.
  * **Custo único da migração:** 2 desenvolvedores × 15 h × R$ 80/h = **R$ 2.400** (premissa da equipe; se forem 15 h no total da dupla, R$ 1.200).
  * **Economia:** cerca de 50% da infraestrutura. Retorno estimado: 19 meses (300 usuários), 6 meses (10.000) e 3 meses (20.000).
  * **Custo de operar a VPS:** a R$ 80/h, apenas 1,6 h por mês de manutenção anula a economia com 300 usuários (5,1 h com 10.000 e 9,0 h com 20.000).
  * **Decisão:** manter a AWS com a base atual e reavaliar perto de 10.000 usuários.

* **Critérios de aceite:**

  * Ferramentas padronizadas e homologadas pela equipe.
  * Integrações estáveis e documentadas (Jira com GitHub, GitHub Actions com a EC2, SonarQube Cloud nos PRs).
  * Versões de Java e Spring Boot alinhadas entre README e `pom.xml` (hoje o README indica Java 21+ e Spring Boot 3+, e o `pom.xml` usa Java 17 e Spring Boot 4.0.6).
  * Custos revisados mensalmente e alerta configurado no AWS Budgets.

---

### 1.3 Implementação

* **Descrição:**
  As entregas chegam ao ambiente por meio de PR aprovado, release ao fim da sprint e deploy em EC2, seguindo as regras de branch e commit do README. Cada entrega é validada antes e depois do deploy e fica rastreável pela chave da tarefa no Jira.

  **Passo a passo de uma entrega:**

  1. Confirmar que a história cumpre a *Definition of Done*: código limpo e testado, documentação atualizada, testes automatizados verdes, critérios de aceite cumpridos, conformidade com LGPD e aprovação do Product Owner.
  2. Mesclar em `develop` com duas aprovações e *Quality Gate* aprovado.
  3. Ao fim da sprint, promover para `release` apenas o que estiver estável.
  4. Executar o deploy em EC2 pelo workflow definido no ES-66. **[A CONFIRMAR: gatilho, servidor de destino, variáveis e secrets utilizados.]**
  5. Rodar o teste de fumaça (seção 1.4) e registrar o resultado na tarefa do Jira.
  6. Em caso de falha, executar o *rollback* para a versão anterior e abrir um hotfix a partir de `release`.

  **Pontos de atenção da implementação:**

  * **Coleta ANEEL sem duplicidade (RF06 e RF07).** O repositório já tem um módulo `enersight-worker`. Confirmar que o agendamento roda só nele (e não na API) e que, ao escalar, a coleta não executa em duplicidade (uma réplica do worker, lock distribuído como ShedLock, e índice de unicidade por lote).
  * **Segredos (RNF01).** Credenciais fora do código e do repositório, via variáveis seguras do GitHub e, na evolução, Secrets Manager e IAM Roles. **[A CONFIRMAR: como os secrets estão hoje.]**
  * **Health check.** Adicionar o Spring Boot Actuator para o Load Balancer verificar a saúde das instâncias.
  * **Backup e retenção (RNF06 e RNF07).** 90 dias de backup e 6 meses de logs, com teste periódico de restauração. A restauração não pode reativar dados já anonimizados.
  * **Logs (RF05).** Separados do banco principal, sem senhas, tokens ou segredos (RNF05).

* **Critérios de aceite:**

  * Entregas concluídas conforme os requisitos estabelecidos.
  * Validação de funcionamento e conformidade realizada (teste de fumaça após o deploy).
  * Disponibilização documentada e rastreável (chave `ES-XX` no branch, commit, PR e tarefa).
  * Possibilidade de *rollback* comprovada.
  * Nenhum segredo exposto no repositório.

---

### 1.4 Testes

* **Descrição:**

  | Tipo | Como é executado | Situação |
  |---|---|---|
  | **Unitários** | JUnit com os starters de teste do Spring Boot, no CI a cada PR | Em uso (dependências no `pom.xml`) |
  | **Integração** | Testcontainers com PostgreSQL e testes de JPA, Flyway e MVC | Em uso (dependências no `pom.xml`) |
  | **Qualidade e cobertura** | JaCoCo gera o relatório e o SonarQube Cloud aplica o *Quality Gate* no PR | Em uso (PR #33 passou no Quality Gate; o arquivo de deploy teve 0% de cobertura em código novo, o que é esperado para um arquivo de deploy) |
  | **Teste de fumaça pós-deploy** | Após cada deploy, verificar login, uma consulta do ranking (RF09) e o carregamento do mapa de calor (RF10) | **A implantar** |
  | **Health check** | Endpoint do Actuator consultado pelo Load Balancer | **A implantar** |
  | **Carga e desempenho** | k6 ou JMeter para validar a hipótese de 150 usuários simultâneos por instância e os tempos de resposta dos filtros (RNF11 e RNF14) | **A implantar** |
  | **Regressão** | Reexecução da suíte automatizada em todo PR para `develop` | Em uso via CI |
  | **Restauração de backup** | Restaurar o backup em ambiente separado e conferir integridade e anonimização (RNF07) | **A implantar** |
  | **Rollback** | Ensaiar a volta para a versão anterior antes de cada release importante | **A implantar** |

  Todos os testes automatizados devem estar verdes antes de qualquer promoção para `release`, conforme a *Definition of Done*.

---

## Próximos passos

* [ ] Completar os itens **[A CONFIRMAR]** lendo o workflow de deploy (ES-66), o compose e os secrets.
* [ ] Simular os três cenários no **AWS Pricing Calculator**, na região São Paulo, incluindo tráfego, Load Balancer e Savings Plans.
* [ ] Rodar o teste de carga e ajustar a projeção de instâncias.
* [ ] Adicionar o Actuator (health check).
* [ ] Configurar o AWS Budgets com alerta de custo.
* [ ] Alinhar Java e Spring Boot entre README e `pom.xml`.
* [ ] Reavaliar Hostinger e AWS quando a base se aproximar de 10.000 usuários.
