# **Deploy Automático – Documentação Técnica**

## **Introdução**

Este documento descreve a função **Deploy Automático** do produto **EnerSight** dentro do ambiente DevOps da Equipe **CoderHood**.

O objetivo é detalhar responsabilidades, atividades, ferramentas e decisões técnicas relacionadas à implantação contínua (CD) dos serviços do projeto, garantindo eficiência, segurança e conformidade com as práticas de CI/CD definidas no pipeline automatizado, que agora utiliza uma arquitetura **Serverless baseada em AWS ECS Fargate**.

---

<a id="secao1"></a>

# **1º Seção: DevOps**

**Foco:** Conceitos, objetivos e planejamento de processos DevOps.

---

## **1. Visão Geral**

### **Objetivo**

O Deploy Automático visa integrar continuamente o código-fonte das aplicações (Backend Java/Spring Boot e Frontend React/Nginx) com o ambiente de execução em nuvem **AWS ECS Fargate** e **RDS PostgreSQL**.
A prática automatiza todo o processo de build, teste, empacotamento e implantação, reduzindo falhas humanas e acelerando a entrega de valor de forma serverless.

### **Relevância para o Projeto**

A automação, fundamentada em **GitOps**, garante maior confiabilidade e rastreabilidade, pois o estado desejado da aplicação é definido pelo código na **branch main**.
A transição para o ECS Fargate elimina a gestão de instâncias EC2, reduzindo sobrecarga operacional e elevando a escalabilidade.

---

<a id="secao2"></a>

# **2º Seção: Produto**

**Foco:** As empresas de distribuição de energia elétrica operam em um ambiente altamente regulado, no qual os indicadores de qualidade do serviço afetam diretamente a conformidade regulatória, a eficiência operacional e o desempenho financeiro. Contudo, informações cruciais sobre a confiabilidade da rede, interrupções no fornecimento e perdas técnicas encontram-se, muitas vezes, dispersas em diversas fontes públicas da ANEEL, tornando a análise fragmentada, lenta e de difícil padronização.

---

## **1. Solução do Produto**

### **Contexto do Problema**

O projeto possui múltiplos componentes (Java Spring Boot, Vue, Python/ETL) que antes exigiam implantação manual em EC2, causando inconsistências e risco de erro humano.

### **Problema**

A ausência de um processo **serverless e seguro** para orquestração de containers dificultava o uso de Task Definitions multi-container e a proteção de credenciais durante o deploy.

### **Objetivo da Solução**

Criar um pipeline de **Continuous Deployment (CD)** com GitHub Actions que:

* compile, teste e empacote as aplicações,
* publique automaticamente imagens no **AWS ECR**,
* atualize o serviço **ECS Fargate** com imagens otimizadas.

### **Solução Proposta**

Pipeline GitHub Actions autenticado via **OIDC (Zero Trust)** para interação com:

* **AWS ECR**: armazenamento de imagens Docker (Multi-Stage).
* **AWS ECS Fargate**: execução e orquestração da aplicação multi-container.
* **AWS RDS**: etapa de migração executada por uma Task Fargate dedicada.

### **Benefícios Esperados**

* Deploys rápidos com **rolling updates** do ECS
* Segurança reforçada via OIDC e Secrets Manager
* Eliminação da gestão de infraestrutura (serverless)
* Imagens leves via Multi-Stage Builds

---

<a id="secao3"></a>

# **3º Seção: Desenvolvimento**

---

## **2. Implementação DevOps**

### **O que foi feito**

* Criação de duas pipelines (Backend/Frontend) convergindo para o mesmo Task Definition multi-container.
* Uso de **OIDC + IAM Role** para autenticação segura do GitHub.
* Adoção de **Multi-Stage Builds** para imagens otimizadas.
* Deploy seletivo com **amazon-ecs-render-task-definition**.
* Configuração de **ALB** roteando `/api/*` para Backend e `/*` para Frontend.

### **Desafios e Soluções**

**Acoplamento do Task Definition:**
Resolvido com render-task-definition para atualizar só o container alterado.

**Segurança de Credenciais:**
Uso de **AWS Secrets Manager**, eliminando variáveis sensíveis expostas.

**Migração de Banco durante o deploy:**
Implementação de uma Task Fargate dedicada, executada antes do rolling update.

### **Ferramentas**

* **CI:** GitHub Actions
* **Registry:** AWS ECR
* **CD:** ECS Fargate, AWS CLI
* **Orquestração:** Task Definition Multi-Container
* **Segurança:** OIDC, IAM Role, Secrets Manager
* **Banco:** RDS PostgreSQL
* **Roteamento:** ALB

### **Justificativas Técnicas**

* ECS Fargate = serverless + escalabilidade horizontal.
* OIDC elimina chaves estáticas (Zero Trust).
* Secrets Manager protege credenciais no runtime.
* Multi-Stage Builds reduzem ataques e aceleram deploys.

---

## **3. Entregas por Sprint**

### **Sprint 1 – MVP Serverless**

* US-01: Configuração das pipelines (Backend/Frontend).
* US-02: Build e push automático das imagens para o ECR.

### **Sprint 2 – Segurança e Orquestração**

* US-03: Autenticação via OIDC + IAM Role.
* US-04: Task Definition multi-container + ALB.
* US-05: Deploy seletivo via render-task-definition.

### **Sprint 3 – Estabilidade e Dados**

* US-06: Secrets Manager para credenciais.
* US-07: Task Fargate para migração.
* US-08: Testes de rolling update e health checks.

---

## **4. Plano de Escalabilidade**

### **1º Mês (MVP)**

Suporte a até **200 usuários**, usando Tasks Fargate mínimas para menor custo.

### **12º Mês**

Escalabilidade para até **4.000 usuários**, usando Auto Scaling com métricas (CPU, requisições ALB).

### **18º Mês**

Atinge até **20.000 usuários**, com otimização contínua de imagens e health checks.
ECS Fargate já oferece **Multi-AZ** nativo.

---

<a id="secao4"></a>

# **4º Seção: Resultado**

## **Conclusão**

A implementação do Deploy Automático baseada em **ECS Fargate + OIDC** aprimorou o ciclo de entrega da Equipe CoderHood.
A arquitetura serverless, aliada a práticas de segurança Zero Trust e otimização de imagens, resultou em um pipeline:

* eficiente
* seguro
* escalável
* de baixo custo operacional

### **Próximos Passos**

* Integrar SAST/DAST ao pipeline
* Evoluir a Task de migração para um pipeline **Flyway/Liquibase** em Lambda
