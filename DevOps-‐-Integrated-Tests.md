# Testes de Integração (Integrated Tests)

<a id="topico1"></a>
## 1. Introdução 

O objetivo de tais testes é validar a comunicação entre os diferentes módulos do sistema, garantindo que todas as partes do projeto funcionem em harmonia. Diferente dos testes unitários, que verificam funções isoladas, o foco dos testes integrados é assegurar que haja coerência, compatibilidade e troca adequada de dados entre as partes que compõem a aplicação, entregando assim uma experiência ideal para o usuário final.

No contexto deste projeto, que integra múltiplos componentes (ETL em Python, Backend em Spring Boot e Front-end em React), os testes de integração são essenciais para garantir que o fluxo de dados ocorra sem inconsistências: desde a extração e transformação de informações no ETL, passando pelo armazenamento e exposição via API, até a exibição dos resultados na interface do usuário

### Objetivos:

* Verificar a correta comunicação entre Frontend, Backend e sistema ETL; 
* Garantir que os endpoints REST do backend sejam consumidos de forma adequada pelo frontend;
* Validar fluxos completos de extração, transformação e carregamento de dados;
* Antecipar falhas em integrações de serviços, reduzindo retrabalho;
* Manter consistência e estabilidade no pipeline DevOps (CI/CD).

<a id="topico2"></a>

## 2. Aplicação no Projeto

Os testes de integração serão realizados de forma progressiva, separando o projeto em três camadas, garantindo a validação completa do fluxo de dados entre os componentes. A primeira etapa abrangerá a "camada inferior", verificando os processos de ETL desenvolvidos em Python e o correto salvamento das informações no banco de dados. Em seguida, serão testadas as integrações da "camada intermediária", responsável pelo backend em Spring, assegurando a comunicação entre o servidor e o banco. Por fim, a "camada superior", composta pelo frontend em React, será validada quanto à correta interação com o backend e à exibição consistente dos dados para o usuário.

### Etapas:

- Seleção de um dos desenvolvedores (critério de familiaridade) como responsável por uma das camadas;
- Criação dos testes pelo responsável da camada;
- Avaliação do teste pelo QA para assegurar a boa qualidade do teste;
- Analise, durante o pull review, dos testes criados, executando-os para assegurar a integração correta das partes.

### Detalhes:

- **Ambiente de testes isolado**: usar banco H2 para o back-end e dados mockados no front-end.
- **Cobertura mínima obrigatória**: 40% de cobertura de código.
- Relatórios de cobertura e logs detalhados, integrados ao pipeline DevOps.

## 2.1. Camadas:

### A) Camada Inferior – ETL e Banco de Dados

- Objetivo: Validar o fluxo de dados desde a extração até o armazenamento.
- Ferramentas: pytest, dados mockados e banco local de testes.
- Descrição: Testes verificarão se o ETL executa corretamente as etapas de extração, transformação e carga, mantendo a integridade dos dados e a consistência dos tipos e formatos.

### B) Camada Intermediária – Back-end (Spring Boot)

- Objetivo: Assegurar a integração entre repositórios, serviços e controladores.
- Ferramentas: JUnit 5, Spring Boot Test e banco de dados em memória H2.
- Descrição: A aplicação será testada utilizando o banco de dados H2, com injeção de dependências e requisições HTTP simuladas. Seu uso permite um isolamento do ambiente de testes, verificando se há a correta persistência dos dados.

### C) Camada Superior – Front-end (React)

- Objetivo: Confirmar o consumo e a exibição correta dos dados da API.
- Ferramentas: Jest, React Testing Library e Mock Service Worker (MSW).
- Descrição: Os testes validarão a integração dos componentes com a API, simulando respostas e verificando se os dados são renderizados corretamente, além de testar o comportamento em casos de erro ou carregamento.

<a id="topico3"></a>

## 3. Tecnologias Utilizadas:
- __JUnit 5__
- __Spring Boot Test__ 
- __Banco de Dados H2__
- __pytest__
- __Jest__