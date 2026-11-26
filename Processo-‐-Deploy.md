# Documentação – Processo | Equipe CoderHood

# Estratégia de CD Automatizado para AWS ECS Fargate via GitHub Actions

## 1. Visão Geral Arquitetural e Decisões Estratégicas

A transição de um processo de deployment manual para um fluxo de
**Continuous Integration/Continuous Deployment (CI/CD)** automatizado
representa um avanço significativo na maturidade operacional.

A implementação proposta utiliza o **GitHub Actions** como orquestrador
central para gerenciar a aplicação hospedada no **AWS ECS Fargate**,
composta por dois containers:

-   **Backend:** Java / Spring Boot
-   **Frontend:** Vue / Nginx

A infraestrutura utiliza **Amazon ECR** para armazenamento das imagens
Docker e **Amazon RDS PostgreSQL** para persistência dos dados.

### 1.1. Revisão do Ambiente Atual e Definição da Arquitetura Alvo

A infraestrutura utiliza o ECS Fargate, que opera em modo serverless,
eliminando a necessidade de gerenciamento direto das instâncias EC2
subjacentes.

A aplicação é composta por dois componentes distintos, porém logicamente
conectados, que residem em uma Task Definition multi-container e
compartilham um **Application Load Balancer (ALB)** como ponto de
entrada.

O objetivo é configurar duas pipelines de CI/CD, disparadas após o merge
de código na branch `main` dos respectivos repositórios:

-   Pipeline do Backend.
-   Pipeline do Frontend.

Ambas interagem com seus respectivos repositórios ECR e com a Task
Definition e o ECS Service compartilhados.

### 1.2. Escopo e Fluxo de CI/CD (GitOps com GitHub Actions)

O fluxo será orientado pelo princípio **GitOps**: o estado desejado da
aplicação é definido pelo código versionado. A aprovação do Pull Request
e o merge subsequente na branch `main` são os gatilhos para a automação.

São definidas duas pipelines:

-   `backend-ci.yml`
-   `frontend-ci.yml`

As etapas gerais são:

1.  **Build e testes:** compilação do código e construção/otimização da
    imagem Docker.
2.  **Tagging e Push:** identificação da imagem com o SHA do commit e
    envio ao Amazon ECR.
3.  **Deployment:** leitura e atualização seletiva da Task Definition,
    registro de uma nova revisão e atualização do ECS Service.

### 1.3. Integração Multi-Pipeline no Fargate

O principal desafio operacional é o acoplamento da Task Definition
multi-container. Quando a pipeline do Backend é executada, ela deve
atualizar a imagem do container Spring Boot sem reverter acidentalmente
a versão do Frontend. O mesmo cuidado vale para a pipeline do Frontend.

A estratégia utiliza a ação
[`aws-actions/amazon-ecs-render-task-definition`](https://github.com/aws-actions/amazon-ecs-render-task-definition).
Ela permite ler um arquivo JSON de Task Definition, atualizar
programaticamente a URI da imagem de um container específico (por meio
do nome do container) e gerar uma nova definição.

Fluxo esperado:

-   A pipeline do Backend injeta a nova imagem do Backend e registra uma
    nova revisão da Task Definition.
-   A pipeline do Frontend injeta a nova imagem do Frontend e registra
    outra revisão, preservando a imagem do Backend atual.
-   O ECS Service utiliza a revisão registrada para executar o rolling
    update.

> **Atenção:** as pipelines devem partir de uma Task Definition
> atualizada ou buscar a revisão ativa antes de registrar uma nova. Isso
> reduz o risco de uma pipeline sobrescrever inadvertidamente a imagem
> atualizada do container parceiro.

#### Visão geral das pipelines

  -------------------------------------------------------------------------
  Componente        Pipeline            Gatilho           Recursos AWS
  ----------------- ------------------- ----------------- -----------------
  Backend           `backend-ci.yml`    Merge para `main` ECR Backend,
  (Java/Spring)                                           container Backend
                                                          na Task
                                                          Definition, ECS
                                                          Service

  Frontend          `frontend-ci.yml`   Merge para `main` ECR Frontend,
  (Vue/Nginx)                                             container
                                                          Frontend na Task
                                                          Definition, ECS
                                                          Service
  -------------------------------------------------------------------------

### 1.4. Integração de Tráfego via Application Load Balancer (ALB)

O ECS Service deve utilizar o modo de rede `awsvpc`, permitindo que o
ALB roteie o tráfego para os IPs das Tasks Fargate.

O ALB é um balanceador de carga de Camada 7 (HTTP/HTTPS) e oferece
roteamento baseado em caminho (*Path-Based Routing*), permitindo que
Backend e Frontend sejam acessados pelo mesmo domínio.

Regras de Listener sugeridas:

1.  **Backend API:** caminhos como `/api/*` direcionados ao Target Group
    do Spring Boot (porta `8080`).
2.  **Frontend:** regra padrão direcionada ao Target Group do Nginx
    (porta `80`), que serve o SPA Vue.

Essa configuração mantém a separação lógica entre os componentes e
centraliza o roteamento no ALB.

------------------------------------------------------------------------

## 2. Fundamentos de Segurança: OIDC e IAM Roles

A segurança é fundamental em uma pipeline automatizada. Em vez de
armazenar chaves de acesso AWS estáticas (`AWS_ACCESS_KEY_ID` e
`AWS_SECRET_ACCESS_KEY`) no GitHub, recomenda-se autenticação federada
por **OpenID Connect (OIDC)**.

O OIDC permite que o GitHub Actions troque um JSON Web Token (JWT),
gerado durante a execução do workflow, por credenciais temporárias do
IAM.

### 2.1. Configuração do Provedor OIDC na AWS

Na AWS, deve ser criado um IAM Identity Provider com os seguintes
parâmetros:

  Parâmetro          Valor
  ------------------ -----------------------------------------------
  Tipo de provedor   OIDC
  URL do provedor    `https://token.actions.githubusercontent.com`
  Audience           `sts.amazonaws.com`

### 2.2. Criação de IAM Role e Princípio do Menor Privilégio

Uma IAM Role (por exemplo, `GitHubActions-CDRole`) será assumida pelo
workflow. A política de confiança (*Trust Policy*) deve restringir quais
repositórios e branches podem assumir essa Role.

#### 2.2.1. Política de Confiança (Trust Policy)

A política deve limitar o acesso ao repositório e à branch autorizada,
por exemplo, `main`.

Exemplo conceitual de condição:

``` json
{
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
      "token.actions.githubusercontent.com:sub": "repo:<owner>/<backend-repo>:ref:refs/heads/main"
    }
  }
}
```

Substitua `<owner>` e `<backend-repo>` pelos valores reais do
repositório. A política equivalente para o Frontend deve restringir o
acesso ao respectivo repositório.

#### 2.2.2. Permissões Mínimas para ECR e ECS

A Role deve conceder apenas as permissões necessárias para realizar o
push de imagens no ECR e atualizar o deployment no ECS.

**Permissões para ECR:**

-   `ecr:GetAuthorizationToken`
-   `ecr:CompleteLayerUpload`
-   `ecr:UploadLayerPart`
-   `ecr:InitiateLayerUpload`
-   `ecr:BatchCheckLayerAvailability`
-   `ecr:PutImage`

As permissões devem ser limitadas aos ARNs dos repositórios ECR
específicos, sempre que aplicável.

**Permissões para ECS:**

-   `ecs:RegisterTaskDefinition`: registrar uma nova revisão da Task
    Definition.
-   `ecs:DescribeTaskDefinition`: consultar a definição atual.
-   `ecs:DescribeServices`: consultar o estado do Service.
-   `ecs:UpdateService`: atualizar o Service e iniciar o deployment.
-   `iam:PassRole`: permitir que a pipeline passe ao ECS a Task
    Execution Role necessária. Essa permissão deve ser limitada ao ARN
    da Role autorizada.

#### Resumo das permissões

  ---------------------------------------------------------------------------------
  Componente              Ações mínimas                     Restrição de recurso
  ----------------------- --------------------------------- -----------------------
  Autenticação            `sts:AssumeRoleWithWebIdentity`   IAM Role autorizada

  ECR Login/Push          `ecr:GetAuthorizationToken`,      Repositórios ECR
                          `ecr:PutImage` e permissões de    específicos
                          upload                            

  Task Definition         `ecs:RegisterTaskDefinition`,     Família de Task
                          `ecs:DescribeTaskDefinition`      Definition

  Deployment              `ecs:DescribeServices`,           ECS Service específico
                          `ecs:UpdateService`               

  Passagem de Role        `iam:PassRole`                    Task Execution Role
                                                            específica
  ---------------------------------------------------------------------------------

### 2.3. Configuração do Workflow YAML

O workflow deve declarar as permissões necessárias para gerar o JWT
usado pelo OIDC. O job que acessa a AWS precisa de `id-token: write`.

Exemplo:

``` yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read

    steps:
      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          role-to-assume: arn:aws:iam::ACCOUNT_ID:role/GitHubActions-CDRole
          aws-region: AWS_REGION
```

Substitua `ACCOUNT_ID`, `AWS_REGION` e o ARN da Role pelos valores do
ambiente.

A eliminação de credenciais estáticas e a restrição do Trust Policy ao
repositório e branch autorizados reduzem a exposição de credenciais. As
operações de assunção de Role podem ser registradas no AWS CloudTrail,
permitindo auditoria.

------------------------------------------------------------------------

## 3. Otimização e Construção de Imagens Docker Multi-Stage

Imagens de container eficientes contribuem para a velocidade e segurança
do deployment. Imagens grandes aumentam o tempo de download pelo Fargate
e a superfície de ataque.

A estratégia recomendada é utilizar **Multi-Stage Builds** em ambos os
repositórios, separando o ambiente de compilação do ambiente final de
execução.

### 3.1. Backend (Java/Spring Boot)

A imagem final deve conter apenas o ambiente necessário para executar a
aplicação, evitando incluir ferramentas de compilação como JDK completo
e Maven.

**Estágio 1 --- Builder:**

-   Utiliza uma imagem com JDK e Maven.
-   Copia o código-fonte e arquivos de configuração.
-   Baixa dependências e compila o projeto.
-   Gera o artefato JAR.

**Estágio 2 --- Runtime/Production:**

-   Utiliza uma imagem menor com JRE.
-   Copia apenas o JAR gerado no estágio anterior.
-   Executa a aplicação.

Exemplo de Dockerfile:

``` dockerfile
# Estágio 1: Builder
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /app

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./
# Copie o código-fonte e demais arquivos necessários
COPY src ./src

RUN ./mvnw clean package

# Estágio 2: Runtime
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

COPY --from=builder /app/target/app.jar app.jar

ENTRYPOINT ["java", "-jar", "app.jar"]
```

> Ajuste o caminho e o nome do JAR conforme a configuração real do
> projeto.

O Multi-Stage Build reduz o tamanho da imagem final, diminui o tempo de
pull pelo Fargate e remove ferramentas de desenvolvimento que não são
necessárias em produção.

### 3.2. Frontend (Vue/Nginx)

Após o build, a aplicação Vue é composta por arquivos estáticos. O
Nginx pode servir esses arquivos em produção, sem incluir Node.js e as
dependências de build na imagem final.

**Estágio 1 --- Build:**

-   Utiliza uma imagem Node.js.
-   Instala as dependências.
-   Executa `npm run build`.
-   Gera os artefatos estáticos.

**Estágio 2 --- Production/Serve:**

-   Utiliza uma imagem Nginx minimalista.
-   Copia os artefatos gerados para o diretório de publicação do Nginx.
-   Copia a configuração customizada do Nginx, quando aplicável.

Exemplo de Dockerfile:

``` dockerfile
# Estágio 1: Build da aplicação Vue
FROM node:18-alpine AS build
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# Estágio 2: Produção com Nginx
FROM nginx:stable-alpine AS production

COPY --from=build /app/build /usr/share/nginx/html
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

> Dependendo da versão e configuração do Vue, o diretório de build
> pode ser `build` ou `dist`. Ajuste o Dockerfile conforme o projeto.

Essa estratégia evita que a imagem de produção contenha dependências de
Node.js e ferramentas desnecessárias.

------------------------------------------------------------------------

## 4. Pipeline de CI/CD: Backend (Java/Spring Boot)

A pipeline do Backend (`backend-ci.yml`) inclui build, testes, envio da
imagem ao ECR, migração de banco de dados (quando aplicável) e
atualização do ECS.

### 4.1. Estrutura Base do Workflow

O workflow deve ser executado após a atualização da branch `main` e
declarar as permissões OIDC necessárias, como `id-token: write`.

### 4.2. Etapas da Pipeline

#### 4.2.1. Setup e Autenticação Segura (OIDC)

O primeiro passo é assumir a IAM Role configurada para o GitHub Actions,
utilizando credenciais temporárias.

#### 4.2.2. Build, Tag e Push da Imagem ECR

1.  **Docker/Buildx:** utilizar `docker/setup-buildx-action` para
    habilitar BuildKit.
2.  **Login no ECR:** autenticar utilizando
    `aws-actions/amazon-ecr-login`.
3.  **Tagging:** identificar a imagem com o SHA do commit (`github.sha`)
    para rastreabilidade. Uma tag adicional como `latest` pode ser
    utilizada, se fizer sentido para o processo.
4.  **Build e Push:** construir a imagem e enviá-la ao ECR usando
    `docker/build-push-action`.

O SHA do commit permite identificar exatamente qual versão do código
originou a imagem implantada.

#### 4.2.3. Migração de Banco de Dados (Estratégia Desacoplada)

Esta é uma etapa crítica para aplicações que utilizam ferramentas como
Liquibase ou Flyway com PostgreSQL.

Em deployments com rolling update, executar migrações automaticamente
durante a inicialização de cada instância da aplicação pode gerar
incompatibilidades entre versões antigas e novas ou falhas de
inicialização.

A estratégia proposta é desacoplar a migração do serviço principal:

1.  Desabilitar a execução automática da migração no container
    principal, conforme a ferramenta utilizada.
2.  Criar uma Task Definition ou container específico para migração.
3.  Executar a task de migração no ECS Fargate por meio de
    `aws ecs run-task`.
4.  Aguardar a conclusão da task.
5.  Validar que a task terminou com sucesso (status `STOPPED` e código
    de saída `0`).
6.  Interromper o deployment caso a migração falhe.
7.  Somente após a migração bem-sucedida, prosseguir para o deployment
    da aplicação.

Essa estratégia reduz o risco de disponibilizar uma versão da aplicação
incompatível com o schema do banco de dados.

#### 4.2.4. Render da Task Definition e Deployment ECS

1.  **Render Task Definition:** utilizar
    `aws-actions/amazon-ecs-render-task-definition` para atualizar a
    imagem do container Backend na Task Definition.
2.  **Registro de nova revisão:** registrar o JSON renderizado usando
    `aws ecs register-task-definition`.
3.  **Atualização do Service:** utilizar `aws ecs update-service` (ou
    uma ação equivalente) para iniciar o rolling update.

A imagem do Backend deve ser identificada pela tag correspondente ao
commit.

------------------------------------------------------------------------

## 5. Pipeline de CI/CD: Frontend (Vue/Nginx)

A pipeline do Frontend (`frontend-ci.yml`) é mais simples, pois não
possui etapa de migração de banco de dados.

### 5.1. Estrutura Base do Workflow

O gatilho e a autenticação devem seguir o mesmo padrão de segurança
adotado pela pipeline do Backend: execução após merge na `main` e
autenticação AWS via OIDC.

### 5.2. Etapas da Pipeline

#### 5.2.1. Setup e Autenticação Segura (OIDC)

Assumir a IAM Role configurada utilizando credenciais temporárias.

#### 5.2.2. Build, Tag e Push da Imagem ECR

1.  Construir a imagem com o Dockerfile Multi-Stage Vue/Nginx.
2.  Identificar a imagem com o SHA do commit.
3.  Enviar a imagem ao repositório ECR do Frontend.

#### 5.2.3. Render da Task Definition e Deployment ECS

A pipeline deve atualizar seletivamente o container `frontend-nginx` na
Task Definition compartilhada.

O processo:

1.  Renderizar a Task Definition atualizando a URI da imagem do
    Frontend.
2.  Registrar uma nova revisão.
3.  Atualizar o ECS Service.

**Atenção à concorrência e à atualização da definição compartilhada:**
se as pipelines partirem de um arquivo JSON estático desatualizado, uma
delas poderá reverter a imagem do outro container. Recomenda-se manter a
definição base atualizada ou consultar a Task Definition ativa antes de
renderizar uma nova revisão.

### 5.3. Comparativo dos Workflows

  -----------------------------------------------------------------------------
  Etapa                   Backend (Java/Spring Boot) Frontend (Vue/Nginx)
  ----------------------- -------------------------- --------------------------
  Autenticação            OIDC, sem chaves estáticas OIDC, sem chaves estáticas

  Build                   Multi-Stage (JDK/JRE)      Multi-Stage (Node/Nginx)

  Destino ECR             Repositório Backend        Repositório Frontend

  Migração DB             Task Fargate dedicada,     Não aplicável
                          quando necessária          

  Render da Task          Atualiza `backend-app`     Atualiza `frontend-nginx`
  Definition                                         

  Deployment              `aws ecs update-service`   `aws ecs update-service`
  -----------------------------------------------------------------------------

------------------------------------------------------------------------

## 6. Gerenciamento do Deployment Conjunto no ECS Fargate

O sucesso da arquitetura depende da orquestração da Task Definition
multi-container e da configuração do ALB.

### 6.1. Task Definition Multi-Container

A Task Definition deve incluir os dois containers em
`containerDefinitions`:

-   `backend-app`: porta `8080` (ou a porta configurada no Spring Boot).
-   `frontend-nginx`: porta `80`.

Os containers devem utilizar as Roles apropriadas para permitir que o
Fargate faça pull das imagens do ECR e acesse segredos.

### 6.2. Estratégia de Rollout

Quando uma pipeline registra uma nova revisão da Task Definition, o ECS
Service inicia um rolling update:

1.  O ECS lança novas Tasks usando a revisão atualizada.
2.  As Tasks passam pelas verificações de saúde do ALB.
3.  Após validação, o tráfego é direcionado às novas Tasks.
4.  As Tasks antigas são drenadas e encerradas, de acordo com a
    configuração do deployment.

Imagens otimizadas reduzem o tempo de pull e inicialização, contribuindo
para um rollout mais rápido.

### 6.3. Configuração de Roteamento via ALB

O ALB realiza o roteamento entre os containers por meio de Target
Groups.

-   **Target Groups:** `tg-backend` na porta `8080` e `tg-frontend` na
    porta `80`.
-   **Tipo de Target:** IP, apropriado para Tasks Fargate no modo de
    rede `awsvpc`.
-   **Health Checks:** configurar endpoints específicos para cada
    componente, como `/actuator/health` no Backend e `/` ou um arquivo
    estático no Frontend.

Os parâmetros de Health Check, como intervalo e limiar de falhas, devem
equilibrar velocidade de deployment e confiabilidade.

#### Tabela de roteamento sugerida

  ------------------------------------------------------------------------------------
  Serviço                  Porta Tipo de     Target Group    Regra          Prioridade
                                 Target                      Listener   
                                                             ALB        
  --------------- -------------- ----------- --------------- ---------- --------------
  Backend (Spring           8080 IP          `tg-backend`    `/api/*`                1
  Boot)                          (Fargate)                              

  Frontend                    80 IP          `tg-frontend`   Regra                  99
  (Vue/Nginx)                    (Fargate)                   padrão     
                                                             `/*`       
  ------------------------------------------------------------------------------------

Essa separação permite que o ALB distribua o tráfego de forma lógica
mesmo quando os containers coexistem na mesma Task.

------------------------------------------------------------------------

## 7. Estratégias Avançadas e Melhores Práticas

### 7.1. Gerenciamento Seguro de Segredos (AWS Secrets Manager)

Credenciais de banco de dados não devem ser armazenadas diretamente como
valores de variáveis `environment` na Task Definition, pois podem ficar
acessíveis a entidades com permissão de leitura sobre a definição.

Recomenda-se utilizar **AWS Secrets Manager** e o parâmetro `secrets` da
Task Definition.

Fluxo:

1.  **Armazenamento:** salvar as credenciais do banco no Secrets
    Manager.
2.  **Task Execution Role:** conceder `secretsmanager:GetSecretValue`
    restrito ao ARN do segredo.
3.  **Task Definition:** referenciar o segredo na configuração do
    container.
4.  **Runtime:** o ECS recupera o segredo e o disponibiliza ao container
    como variável de ambiente.

Exemplo conceitual:

``` json
{
  "containerDefinitions": [
    {
      "name": "backend-app",
      "secrets": [
        {
          "name": "DB_PASSWORD",
          "valueFrom": "arn:aws:secretsmanager:REGION:ACCOUNT_ID:secret:SECRET_NAME"
        }
      ]
    }
  ]
}
```

Substitua os valores ilustrativos pelo ARN e nomes adequados ao
ambiente.

A combinação de OIDC para credenciais da pipeline e Secrets Manager para
credenciais da aplicação ajuda a evitar credenciais estáticas e
exposição de dados sensíveis.

### 7.2. Confirmação da Estratégia de Migração de Banco de Dados

A migração de schema deve ocorrer antes do deployment principal, quando
o projeto exigir migrações controladas.

A Task de Migração deve:

-   Utilizar container que contenha as ferramentas e scripts de
    migração.
-   Ter permissões apropriadas para acessar e alterar o schema do banco.
-   Executar a migração (por exemplo, Flyway ou Liquibase).
-   Ser iniciada pela pipeline via `aws ecs run-task`.
-   Ter seu resultado validado.
-   Impedir o deployment principal caso falhe.

A separação entre migração e aplicação reduz riscos durante rolling
updates e ajuda a manter a consistência entre código e banco de dados.

------------------------------------------------------------------------


# 🧩 5. Proposta Técnica de Infraestrutura — AWS ECS

## 5.1. Arquitetura Proposta

A proposta de infraestrutura do EnerSight utiliza o Amazon ECS (Elastic Container Service) com AWS Fargate para execução dos containers da aplicação, permitindo escalabilidade horizontal, isolamento de serviços e redução da necessidade de gerenciamento direto de servidores.

A arquitetura é composta por:

- **Frontend:** Vue.js + TypeScript + Vite, compilado em arquivos estáticos e servido por Nginx em container.
- **Backend:** Java + Spring Boot, responsável pela API REST, autenticação, regras de negócio e processamento.
- **Banco de Dados:** PostgreSQL com PostGIS, responsável pelo armazenamento relacional, analítico e geoespacial.
- **Amazon ECS Fargate:** execução e gerenciamento dos containers.
- **Amazon ECR:** armazenamento das imagens Docker.
- **Application Load Balancer (ALB):** distribuição de requisições e gerenciamento de tráfego.
- **Amazon RDS:** banco de dados gerenciado.
- **AWS Secrets Manager:** armazenamento seguro de credenciais e secrets.
- **Amazon CloudWatch:** monitoramento, logs e métricas.

### 5.1.1. Fluxo da Arquitetura

```mermaid
flowchart TD
    A[Usuários] --> B[HTTPS / Internet]
    B --> C[Application Load Balancer]

    C --> D[ECS Service - Frontend]
    C --> E[ECS Service - Backend]

    D --> F[Vue.js + Vite + Nginx]
    E --> G[Java Spring Boot API]

    G --> H[Amazon RDS PostgreSQL + PostGIS]

    I[GitHub Actions] --> J[Build Docker Images]
    J --> K[Amazon ECR]
    K --> L[AWS ECS Fargate]

    L --> D
    L --> E

    E --> M[Amazon CloudWatch]
    D --> M
```

### 5.1.2. Responsabilidade dos Componentes

| Componente | Responsabilidade |
|---|---|
| Amazon ECS | Orquestração, gerenciamento e execução dos containers. |
| AWS Fargate | Execução serverless dos containers, sem gerenciamento direto de servidores EC2. |
| Amazon ECR | Armazenamento e versionamento das imagens Docker. |
| Application Load Balancer | Distribuição de requisições e verificação de saúde dos serviços. |
| Amazon RDS PostgreSQL | Banco de dados relacional gerenciado. |
| PostGIS | Extensão para armazenamento, consultas e processamento geoespacial. |
| AWS Secrets Manager | Armazenamento seguro de credenciais e secrets. |
| Amazon CloudWatch | Monitoramento, logs, métricas e alertas. |
| GitHub Actions | Automação de build, publicação e deploy. |

---

# 🟢 5.2. Cenário 1 — Produção Inicial (até 30 usuários simultâneos)

**Período:** Deploy inicial / MVP

**Objetivo:** Manter o EnerSight disponível com baixo custo operacional, recursos suficientes para execução das aplicações e facilidade de manutenção.

### 5.2.1. Configuração Proposta

| Função | Recurso AWS | Configuração Sugerida | Observações |
|---|---|---|---|
| **Frontend** | ECS Fargate | 0,5 vCPU / 1 GB RAM / 1 task | Vue compilado e servido por Nginx em container. |
| **Backend** | ECS Fargate | 1 vCPU / 2 GB RAM / 1 task | Java Spring Boot executando API REST, autenticação e regras de negócio. |
| **Banco de Dados** | Amazon RDS PostgreSQL | db.t4g.small / 2 GB RAM | PostgreSQL com PostGIS para dados geográficos e indicadores. |
| **Banco / Storage** | Amazon RDS | 30 GB SSD / Single-AZ | Armazenamento inicial para dados relacionais e geoespaciais. |
| **Load Balancer** | Application Load Balancer | 1 ALB | HTTPS, distribuição de requisições e health checks. |
| **Imagens Docker** | Amazon ECR | Repositórios separados | Armazenamento das imagens frontend e backend. |
| **Logs** | Amazon CloudWatch | Monitoramento básico | Logs da aplicação Spring e containers. |
| **Segurança** | IAM + Secrets Manager | Acesso restrito | Credenciais do banco, JWT e secrets fora do código. |
| **Rede** | VPC | Subnets públicas e privadas | ALB exposto; backend e banco isolados de acesso público. |

### 5.2.2. Estimativa de Custo Mensal — MVP

| Serviço | Configuração | USD/mês estimado | BRL/mês estimado |
|---|---|---:|---:|
| ECS Fargate — Frontend | 0,5 vCPU / 1 GB | US$ 31 | R$ 180 |
| ECS Fargate — Backend | 1 vCPU / 2 GB | US$ 62 | R$ 360 |
| RDS PostgreSQL | db.t4g.small | US$ 50 | R$ 290 |
| RDS Storage | 30 GB | US$ 7 | R$ 41 |
| Application Load Balancer | 1 ALB + utilização baixa | US$ 33 | R$ 191 |
| ECR + CloudWatch | Uso básico | US$ 10 | R$ 58 |
| **Total estimado** | | **US$ 193** | **R$ 1.120/mês** |
| **Total anual estimado** | | **US$ 2.316** | **R$ 13.440/ano** |

> Valores aproximados, não uma cotação oficial. Referência de câmbio utilizada: US$ 1 ≈ R$ 5,80. O custo real depende da configuração escolhida, armazenamento, transferência de dados, logs, impostos e consumo do ALB.

### 5.2.3. Considerações Técnicas

Para o primeiro deploy, é possível manter uma única task para cada serviço.

Essa configuração reduz custos, mas não oferece alta disponibilidade completa. Caso a task do backend falhe, o ECS poderá reiniciá-la, porém haverá interrupção durante o processo de recuperação.

O dimensionamento inicial deve priorizar a validação do funcionamento da aplicação, consumo real de recursos e comportamento das consultas analíticas e geoespaciais.

---

# 🟠 5.3. Cenário 2 — Escalonamento Intermediário (~2.000 usuários cadastrados)

**Período:** Crescimento / expansão de utilização

**Objetivo:** Atender maior volume de usuários e requisições, garantindo que o frontend e o backend possam escalar independentemente.

### 5.3.1. Configuração Proposta

| Função | Recurso AWS | Configuração Sugerida | Observações |
|---|---|---|---|
| **Frontend** | ECS Fargate | 2 × 0,5 vCPU / 1 GB RAM | Distribuição de tarefas, maior tolerância a falhas e capacidade para servir múltiplas requisições. |
| **Backend** | ECS Fargate | 3 × 1 vCPU / 2 GB RAM | Replicação das APIs Spring Boot, permitindo distribuir requisições entre tasks. |
| **Banco de Dados** | Amazon RDS PostgreSQL | db.t4g.medium / 4 GB RAM | Maior memória e capacidade para consultas, filtros, operações geoespaciais e acesso simultâneo. |
| **Banco / Storage** | Amazon RDS | 100 GB SSD / Single-AZ | Capacidade adicional para crescimento de dados. |
| **Load Balancer** | Application Load Balancer | 1 ALB | Distribui requisições para as tasks saudáveis do backend e frontend. |
| **Imagens Docker** | Amazon ECR | Repositórios versionados | Pipeline de build e publicação para os serviços. |
| **Logs** | CloudWatch | Monitoramento ampliado | Métricas de CPU, memória, erros, latência e logs centralizados. |
| **Segurança** | IAM + Secrets Manager | Políticas específicas | Permissões por serviço e secrets protegidos. |
| **Rede** | VPC | Separação por subnets | ALB público, ECS e RDS em rede privada. |

### 5.3.2. Estimativa de Custo Mensal — Escalonamento Intermediário

| Serviço | Configuração | USD/mês estimado | BRL/mês estimado |
|---|---|---:|---:|
| ECS Fargate — Frontend | 2 × 0,5 vCPU / 1 GB | US$ 62 | R$ 360 |
| ECS Fargate — Backend | 3 × 1 vCPU / 2 GB | US$ 186 | R$ 1.079 |
| RDS PostgreSQL | db.t4g.medium | US$ 100 | R$ 580 |
| RDS Storage | 100 GB | US$ 22 | R$ 128 |
| Application Load Balancer | 1 ALB + maior utilização | US$ 33 | R$ 191 |
| ECR + CloudWatch | Uso ampliado | US$ 25 | R$ 145 |
| **Total estimado** | | **US$ 428** | **R$ 2.483/mês** |
| **Total anual estimado** | | **US$ 5.136** | **R$ 29.796/ano** |

### 5.3.3. Estratégia de Escalabilidade

Nesse estágio, o ECS pode trabalhar com escalabilidade horizontal:

- **Frontend:** de 2 para 4 tasks conforme necessidade.
- **Backend:** de 3 para 6 tasks de acordo com CPU, memória e volume de requisições.
- **Banco:** upgrade vertical da instância RDS quando CPU, memória ou consultas se tornarem gargalos.
- **ALB:** distribui automaticamente o tráfego entre tasks saudáveis.

Para o EnerSight, o backend é especialmente importante porque consultas analíticas, agregações de DEC/FEC e operações espaciais podem consumir mais CPU e memória do que requisições comuns de cadastro.

---

# 🔴 5.4. Cenário 3 — Escalonamento Avançado (~10.000 usuários cadastrados)

**Período:** Expansão / operação de maior porte

**Objetivo:** Sustentar crescimento significativo, maior volume de consultas geoespaciais, múltiplos usuários simultâneos, redundância e maior disponibilidade.

### 5.4.1. Configuração Proposta

| Função | Recurso AWS | Configuração Sugerida | Observações |
|---|---|---|---|
| **Frontend** | ECS Fargate | 3 × 0,5 vCPU / 1 GB RAM | Replicação em diferentes zonas de disponibilidade. |
| **Backend** | ECS Fargate | 6 × 2 vCPU / 4 GB RAM | Capacidade horizontal para API Spring Boot, consultas e processamento. |
| **Banco de Dados** | Amazon RDS PostgreSQL | db.r6g.large / 16 GB RAM | Instância com maior capacidade de memória e CPU. |
| **Banco / HA** | Amazon RDS Multi-AZ | Instância standby | Recuperação em caso de falha na zona de disponibilidade. |
| **Armazenamento** | RDS SSD | 300 GB | Crescimento de dados analíticos e geoespaciais. |
| **Load Balancer** | Application Load Balancer | 1 ALB | Distribuição em múltiplas zonas e health checks. |
| **Imagens Docker** | Amazon ECR | Repositórios com versionamento | Controle das imagens e histórico de releases. |
| **Logs** | CloudWatch | Logs e dashboards | Observabilidade, alertas, erros, latência e consumo. |
| **Segurança** | IAM + Secrets Manager | Gestão centralizada | Controle de acesso e secrets. |
| **Rede** | VPC | Multi-AZ | Subnets públicas e privadas, isolamento e redundância. |

### 5.4.2. Estimativa de Custo Mensal — Escalonamento Avançado

| Serviço | Configuração | USD/mês estimado | BRL/mês estimado |
|---|---|---:|---:|
| ECS Fargate — Frontend | 3 × 0,5 vCPU / 1 GB | US$ 93 | R$ 539 |
| ECS Fargate — Backend | 6 × 2 vCPU / 4 GB | US$ 743 | R$ 4.309 |
| RDS PostgreSQL Multi-AZ | db.r6g.large | US$ 682 | R$ 3.956 |
| RDS Storage | 300 GB, estimativa Multi-AZ | US$ 132 | R$ 766 |
| Application Load Balancer | 1 ALB + maior utilização | US$ 50 | R$ 290 |
| ECR + CloudWatch | Uso ampliado | US$ 80 | R$ 464 |
| **Total estimado** | | **US$ 1.780** | **R$ 10.324/mês** |
| **Total anual estimado** | | **US$ 21.360** | **R$ 123.888/ano** |

> Estimativa de arquitetura de maior disponibilidade. Valores de RDS Multi-AZ e armazenamento são aproximações para planejamento e devem ser confirmados na AWS Pricing Calculator. Não contempla custos adicionais de transferência de dados, WAF, NAT Gateway, backups excedentes, impostos, suporte e serviços adicionais.

### 5.4.3. Estratégia de Escalabilidade

Nesse cenário, a arquitetura permite escalar serviços individualmente:

- **Frontend Vue:** pode aumentar a quantidade de tasks sem alterar o backend.
- **Backend Spring Boot:** escalabilidade horizontal, com múltiplas instâncias independentes.
- **Banco PostgreSQL/PostGIS:** aumento de recursos, otimização de índices geoespaciais, consultas e possibilidade futura de réplicas de leitura.
- **ECS Auto Scaling:** aumentar ou reduzir tasks conforme métricas de CPU, memória e demanda.
- **Multi-AZ:** operação em zonas distintas para reduzir impacto de falhas de infraestrutura.
- **CI/CD:** publicação automatizada de novas imagens via GitHub Actions, ECR e ECS.

Para o EnerSight, eu priorizaria o escalonamento do backend Spring Boot e a otimização do banco PostgreSQL/PostGIS antes de aumentar indiscriminadamente todos os recursos, pois consultas geográficas e análises de indicadores podem ser os principais gargalos.

---

# 📊 5.5. Conclusão Comparativa

| Fase | Escala estimada | ECS Frontend | ECS Backend | Banco | Custo mensal estimado | Recomendação |
|---|---|---|---|---|---:|---|
| **1 – MVP** | Até 30 simultâneos | 1 task | 1 task | 2 GB RAM | **R$ 1.120** | Operação inicial, validar produto e funcionalidades. |
| **2 – Intermediária** | ~2.000 usuários cadastrados | 2 tasks | 3 tasks | 4 GB RAM | **R$ 2.483** | Crescimento e escalabilidade horizontal. |
| **3 – Avançada** | ~10.000 usuários cadastrados | 3 tasks | 6 tasks | 16 GB RAM + Multi-AZ | **R$ 10.324** | Maior disponibilidade e estrutura corporativa. |

### 5.5.1. Comparativo de Custos

```mermaid
xychart-beta
    title "Estimativa de custo mensal por cenário"
    x-axis ["MVP", "Intermediário", "Avançado"]
    y-axis "Custo mensal (R$)" 0 --> 11000
    bar [1120, 2483, 10324]
```

Os valores apresentados são projeções de infraestrutura e não representam uma cotação final da AWS.

---

# ⚙️ 5.6. Fluxo de Deploy e Funcionamento

O modelo proposto permite automatizar o processo de entrega do EnerSight.

```mermaid
flowchart TD
    A[Desenvolvedor] --> B[GitHub]
    B --> C[GitHub Actions]

    C --> D[Build Java Spring Boot]
    C --> E[Build Vue + Vite]

    D --> F[Docker Image Backend]
    E --> G[Docker Image Frontend]

    F --> H[Amazon ECR]
    G --> H

    H --> I[AWS ECS Fargate]

    I --> J[Application Load Balancer]
    J --> K[Usuários]

    I --> L[Amazon RDS PostgreSQL + PostGIS]

    I --> M[Amazon CloudWatch]
```

## 5.6.1. Etapas do Pipeline

| Etapa | Descrição |
|---|---|
| 1. Commit | Desenvolvedor envia alterações para o GitHub. |
| 2. CI/CD | GitHub Actions inicia automaticamente o pipeline. |
| 3. Build Backend | Maven compila a aplicação Java Spring Boot e executa verificações. |
| 4. Build Frontend | Node.js executa o build da aplicação Vue com Vite. |
| 5. Docker Build | São geradas imagens Docker independentes para backend e frontend. |
| 6. ECR | Imagens são publicadas nos repositórios Amazon ECR. |
| 7. ECS Deploy | ECS atualiza os serviços com as novas imagens. |
| 8. Health Checks | ALB e ECS verificam a saúde dos containers. |
| 9. Disponibilização | Aplicação atualizada fica disponível aos usuários. |

---

# 📌 5.7. Recomendação Técnica para o EnerSight

Recomenda-se adotar o **Cenário 1 como arquitetura inicial**, estruturando o projeto para permitir a transição para o Cenário 2 sem mudanças significativas no código.

O backend Spring Boot deve ser stateless sempre que possível, com sessões, dados e estado persistente mantidos fora das tasks, principalmente no banco de dados. Isso permite que várias instâncias da API funcionem simultaneamente.

O frontend Vue pode ser compilado em arquivos estáticos e servido por Nginx em um container leve, reduzindo o consumo de recursos.

O PostgreSQL/PostGIS merece atenção especial, porque a aplicação não é apenas CRUD: possui processamento de dados públicos, indicadores de distribuição elétrica, consultas analíticas e visualização geográfica.

O dimensionamento do banco deverá ser baseado principalmente no volume de dados, complexidade das queries, índices espaciais e concorrência.

Para a fase inicial, não é recomendado Kubernetes (EKS). O ECS Fargate atende ao propósito de orquestração de containers com menor complexidade operacional e permite evoluir a arquitetura conforme a demanda real, sem antecipar custos e esforço de administração de um cluster Kubernetes.

---

## 8. Conclusões e Recomendações

A implementação de CI/CD automatizado para AWS ECS Fargate eleva a
maturidade operacional, com foco em segurança, eficiência e resiliência.

### Recomendações principais

1.  **Adotar OIDC:** substituir chaves de acesso AWS estáticas por
    credenciais federadas e temporárias do GitHub Actions. Restringir o
    Trust Policy ao repositório e branch autorizados.
2.  **Otimizar imagens Docker:** adotar Multi-Stage Builds no Backend
    (JDK/JRE) e Frontend (Node/Nginx) para reduzir tamanho e tempo de
    deployment.
3.  **Gerenciar a Task Definition compartilhada:** utilizar
    `amazon-ecs-render-task-definition` para atualizar seletivamente a
    imagem do container. Manter a definição base atualizada ou buscar a
    Task Definition ativa para reduzir o risco de regressão do container
    parceiro.
4.  **Desacoplar migrações:** executar migrações de banco por Task
    dedicada antes do deployment principal. Se a migração falhar,
    interromper o processo.
5.  **Gerenciar segredos:** utilizar AWS Secrets Manager e o parâmetro
    `secrets` na Task Definition para credenciais sensíveis.

A implementação dessa arquitetura pode resultar em deployments mais
rápidos, seguros e confiáveis, reduzindo intervenções manuais e
proporcionando um ciclo de vida de código mais automatizado e auditável.

------------------------------------------------------------------------

## 9. Referências

1.  [Creating an Amazon ECS task definition using the console --- AWS
    Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/create-task-definition.html)
2.  [aws-actions/amazon-ecs-render-task-definition ---
    GitHub](https://github.com/aws-actions/amazon-ecs-render-task-definition)
3.  [Modifying an Amazon ECS task definition --- AWS
    Documentation](https://docs.aws.amazon.com/codecatalyst/latest/userguide/render-ecs-action.html)
4.  [Use an Application Load Balancer for Amazon ECS --- AWS
    Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/alb.html)
5.  [Shared Application Load Balancer for multiple AWS Fargate services
    --- Containers on
    AWS](https://containersonaws.com/pattern/cdk-shared-alb-for-amazon-ecs-fargate-service)
6.  [Use IAM roles to connect GitHub Actions to AWS --- AWS Security
    Blog](https://aws.amazon.com/blogs/security/use-iam-roles-to-connect-github-actions-to-actions-in-aws/)
7.  [configure-aws-credentials ---
    GitHub](https://github.com/aws-actions/configure-aws-credentials)
8.  [IAM permissions for pushing an image to an Amazon ECR private
    repository --- AWS
    Documentation](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-push-iam.html)
9.  [amazon-ecr-login ---
    GitHub](https://github.com/aws-actions/amazon-ecr-login)
10. [Deploying to Amazon Elastic Container Service --- GitHub
    Docs](https://docs.github.com/actions/guides/deploying-to-amazon-elastic-container-service)
11. [Multi-stage builds --- Docker
    Docs](https://docs.docker.com/build/building/multi-stage/)
12. [Multi-stage builds --- Docker
    Docs](https://docs.docker.com/get-started/docker-concepts/building-images/multi-stage-builds/)
13. [Creating Docker images with Spring Boot ---
    Spring](https://spring.io/blog/2020/01/27/creating-docker-images-with-spring-boot-2-3-0-m1/)
14. [Dockerizing a VueApp with Nginx, using multi-stage builds ---
    GitHub](https://github.com/bahachammakhi/docker-Vue-nginx-blog)
15. [How to Dockerize a Vue App --- Docker
    Blog](https://www.docker.com/blog/how-to-dockerize-a-Vue-app/)
16. [GitHub Action to build and push Docker images with Buildx ---
    GitHub](https://github.com/docker/build-push-action)
17. [Optimizing Deployments: Decoupled Liquibase Migrations ---
    Medium](https://medium.com/@ankit.deo/optimizing-deployments-decoupled-liquibase-migrations-131e1d931fb6)
18. [Pass an individual environment variable to an Amazon ECS container
    --- AWS
    Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/taskdef-envfiles.html)
19. [Specifying sensitive data using Secrets Manager secrets in Amazon
    ECS --- AWS
    Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data-tutorial.html)
20. [Pass sensitive data to an Amazon ECS container --- AWS
    Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/specifying-sensitive-data.html)
21. [Cloud data migration guide ---
    Liquibase](https://www.liquibase.com/resources/guides/cloud-data-migration-database-migration-to-the-cloud)

# 📚 5.8. Fontes de Referência

- [AWS Fargate – Pricing](https://aws.amazon.com/fargate/pricing/) — cobrança baseada nos recursos de vCPU, memória e armazenamento alocados às tasks.
- [AWS Elastic Load Balancing – Pricing](https://aws.amazon.com/elasticloadbalancing/pricing/) — cobrança por horas de utilização e unidades LCU do ALB.
- [Amazon RDS PostgreSQL – Pricing](https://aws.amazon.com/rds/postgresql/pricing/) — opções de instâncias, Single-AZ, Multi-AZ e armazenamento.
- [AWS Pricing Calculator](https://calculator.aws/) — ferramenta oficial para simulação de custos.
- [Amazon ECS](https://aws.amazon.com/ecs/) — serviço de orquestração de containers.
- [AWS Fargate](https://aws.amazon.com/fargate/) — execução de containers sem gerenciamento direto de servidores.
- [Amazon ECR](https://aws.amazon.com/ecr/) — registro gerenciado de imagens Docker.
- [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) — monitoramento, métricas, logs e alertas.

> Os valores são projeções para planejamento. Antes de apresentar o orçamento definitivo, é necessário simular as configurações exatas na AWS Pricing Calculator, pois a região São Paulo tem custos superiores a muitas outras regiões.

------------------------------------------------------------------------

