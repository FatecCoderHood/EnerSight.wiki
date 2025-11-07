## Introdução

Este documento descreve a função **Deploy Automático** dentro do ambiente DevOps da **Equipe Neo Horizon**.

O objetivo é detalhar responsabilidades, atividades, ferramentas e decisões técnicas relacionadas à implantação contínua (CD) dos serviços do projeto, garantindo eficiência, segurança e conformidade com as práticas de CI/CD definidas no pipeline automatizado.

---

<a id="secao1"></a>

### 1º Seção: **DevOps**

**Foco:** Conceitos, objetivos e planejamento de processos DevOps.

#### 1. Visão Geral

* **Objetivo:**  
  O Deploy Automático visa integrar continuamente o código-fonte das aplicações (Backend, Frontend e ETL) com o ambiente de execução em nuvem (AWS EC2 e RDS). A prática automatiza todo o processo de build, teste, empacotamento e implantação, reduzindo falhas humanas e acelerando a entrega de valor.

* **Relevância para o projeto:**  
  Essa automação garante maior confiabilidade e rastreabilidade nas entregas. Ao adotar CI/CD, o time evita processos manuais, reduz downtime e assegura que cada nova versão seja implantada de forma padronizada e segura.

---

<a id="secao2"></a>

### 2º Seção: **Produto**

**Foco:** Descrição do problema e da solução proposta.

#### 1. Solução do Produto

* **Contexto do Problema:**  
  O projeto envolve múltiplos componentes (Java Spring Boot, React, Python/ETL) que precisavam ser implantados manualmente, exigindo conhecimento técnico e tempo do time.

* **Problema:**  
  A ausência de um processo automatizado dificultava a integração entre os serviços, gerando inconsistências e risco de erro humano durante o deploy.

* **Objetivo da Solução:**  
  Criar um pipeline de **Continuous Deployment (CD)** capaz de compilar, testar, empacotar e publicar automaticamente as aplicações em uma infraestrutura AWS.

* **Solução Proposta:**  
  Implantação de um pipeline **GitHub Actions** com integração ao **AWS EC2** e **RDS**, utilizando **SSH seguro e Docker Compose** para orquestrar o ambiente.  
  O backend é empacotado em container Docker, o frontend é servido via Nginx, e o ETL Python é agendado como job automatizado.

* **Benefícios Esperados:**  
  - Deploys consistentes e rastreáveis.  
  - Menor tempo entre desenvolvimento e entrega.  
  - Redução de falhas humanas.  
  - Ambiente seguro e econômico dentro do **AWS Free Tier**.

---

<a id="secao3"></a>

### 3º Seção: **Desenvolvimento**

#### 2. Implementação DevOps

* **O que foi feito:**  
  - Criação de um **pipeline multi-stage no GitHub Actions**, com estágios de build, teste, empacotamento e deploy.  
  - Uso de **Docker Compose** para coordenar a execução dos contêineres (Spring Boot + Nginx + ETL).  
  - Deploy automático via **SSH seguro** na instância **EC2**.  
  - Execução de **migrações de banco de dados** (Flyway/Liquibase) antes da atualização da aplicação.  
  - Configuração de **AWS RDS** como banco de dados gerenciado e integração direta ao pipeline.  

* **Desafios e soluções:**  
  - **Gerenciamento de múltiplas linguagens:** resolvido com actions específicas (setup-java, setup-node, setup-python).  
  - **Segurança de credenciais:** solucionada com autenticação via **OpenID Connect (OIDC)** e **IAM Role** da AWS, eliminando chaves estáticas.  
  - **Limite do AWS Free Tier:** mitigado com **shutdown automatizado via Lambda e CloudWatch Events**, preservando o consumo mensal.  

* **Ferramentas:**  
  - **Integração Contínua / CI:** GitHub Actions  
  - **Implantação / CD:** SSH Action + Docker Compose  
  - **Infraestrutura:** AWS EC2, AWS RDS  
  - **Monitoramento:** AWS CloudWatch e Billing Alerts  
  - **Gerenciamento de Dependências:** Maven, NPM, Pipenv  

* **Justificativas Técnicas:**  
  - O **GitHub Actions** foi escolhido pela integração nativa com repositórios e custo zero.  
  - O **AWS RDS** elimina a sobrecarga operacional de manutenção de bancos de dados.  
  - O **Docker Compose** simplifica a orquestração e garante implantações atômicas.  
  - O uso de **OIDC + IAM Role** aumenta a segurança e conformidade com práticas modernas de DevSecOps.  

---

#### 3. Entregas por Sprint

* **Sprint 1 – MVP**
  - US-01: Configuração do pipeline inicial no GitHub Actions.  
  - US-02: Build automatizado do backend e frontend.  

* **Sprint 2 – Melhorias**
  - US-03: Integração com EC2 e RDS via Docker Compose.  
  - US-04: Adição de migrações automáticas e variáveis de ambiente seguras.  

* **Sprint 3 – Otimização**
  - US-05: Automação de desligamento de instâncias (Lambda + CloudWatch).  
  - US-06: Implementação de monitoramento e alertas de custos AWS.  

---

#### 4. Plano de Escalabilidade

O ambiente foi planejado para suportar o crescimento progressivo do número de usuários ao longo dos meses iniciais do projeto:

- **1º Mês:** Suporte a **até 200 usuários simultâneos**, utilizando uma instância **EC2 t3.micro** e banco de dados **RDS Single-AZ** dentro do limite do **AWS Free Tier**.  
- **12º Mês:** Escalonamento para **até 4.000 usuários**, com aumento da capacidade da instância para **t3.small** ou **t3.medium**, além da otimização de cache e balanceamento via **Nginx**.  
- **18º Mês:** Expansão para **até 20.000 usuários**, com possibilidade de migração para **AWS ECS (Elastic Container Service)** ou **Auto Scaling Group** em múltiplas zonas de disponibilidade (Multi-AZ), garantindo alta disponibilidade e tolerância a falhas.  

Essa estratégia de crescimento modular garante **escalabilidade horizontal e vertical**, permitindo que o sistema acompanhe o aumento de demanda de forma controlada e sustentável, sem comprometer desempenho nem ultrapassar o orçamento previsto.

---

<a id="secao4"></a>

### 4º Seção: **Resultado**

#### **Conclusão**

A implementação do **Deploy Automático** proporcionou à Equipe Neo Horizon um pipeline confiável, seguro e de baixo custo.  
O uso combinado de **GitHub Actions, Docker e AWS Free Tier** reduziu a complexidade operacional e aumentou a eficiência das entregas.  

Como próximos passos, planeja-se evoluir para **observabilidade avançada (Prometheus + Grafana)** e **integração com pipelines de testes automatizados**, aprimorando ainda mais a maturidade DevOps do projeto.
