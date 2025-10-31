# Testes de Qualidade (QA)

<a id="topico1"></a>

## 1. Introdução

O objetivo dos testes de QA no processo é garantir que o sistema esteja em conformidade com os critérios de qualidade, evitando falhas críticas antes do deploy em produção. Diferente dos testes de integração ou unitários, o foco do QA é validar o **comportamento do sistema como um todo**, incluindo performance, segurança, conformidade com padrões de código e usabilidade.

No contexto deste projeto, que integra múltiplos componentes (ETL em Python, Backend em Spring Boot e Front-end em React), o QA assegura que:

* As funcionalidades estão consistentes e sem regressões;
* O código segue padrões de qualidade (legibilidade, manutenção e segurança);
* O deploy no ambiente de QA seja estável antes da liberação em produção.

### Objetivos:

* Detectar e corrigir erros antes que cheguem ao usuário final;
* Validar padrões de código e boas práticas via ferramentas de análise estática;
* Assegurar cobertura mínima de testes e execução correta de pipelines CI/CD;
* Integrar relatórios de qualidade com dashboards de monitoramento.

<a id="topico2"></a>

## 2. Aplicação no projeto

Os testes de QA serão aplicados em **três frentes principais**: análise estática de código, execução de testes automatizados/manuais e validação de performance e segurança.

### Etapas:

* Execução de análise estática de código com **SonarQube / Sonar Scanner**;
* Execução de testes automatizados (unitários e integração) via CI/CD;
* Testes manuais exploratórios e de usabilidade realizados pelo QA;
* Testes de performance e segurança em ambiente controlado.

### Detalhes:

* **Ambiente isolado de QA**: usar banco H2 para backend e dados mockados para frontend e ETL;
* **Cobertura mínima obrigatória**: 40% de cobertura de código;
* Relatórios detalhados e logs integrados ao pipeline CI/CD.

<a id="topico3"></a>

## 3. Camadas e ferramentas

### A) Camada inferior – ETL e banco de dados

* **Objetivo**: Validar a execução correta do fluxo de dados desde a extração até o armazenamento.
* **Ferramentas**: pytest, dados mockados, banco de testes H2.
* **Descrição**: Testes verificam se o ETL mantém a integridade dos dados e consistência dos tipos e formatos.

### B) Camada intermediária – Backend (Spring boot)

* **Objetivo**: Garantir a integração correta entre repositórios, serviços e controladores.
* **Ferramentas**: JUnit 5, Spring Boot Test, H2 Database.
* **Descrição**: Testes simulam requisições HTTP e verificam persistência de dados, execução de serviços e chamadas entre camadas, isolando o ambiente de produção.

### C) Camada superior – Frontend (React)

* **Objetivo**: Confirmar o consumo correto da API e exibição de dados.
* **Ferramentas**: Jest, React Testing Library, Mock Service Worker (MSW).
* **Descrição**: Testes validam a renderização correta de dados, tratamento de erros e comportamento em fluxos de carregamento.

### D) Análise estática

* **Objetivo**: Detectar bugs, code smells e vulnerabilidades antes do deploy.
* **Ferramentas**: SonarQube / Sonar Scanner.
* **Descrição**: Scanner de código integrado ao CI/CD, gerando relatórios de cobertura de testes, complexidade, duplicação e problemas de segurança.

### E) Performance e segurança

* **Objetivo**: Garantir que o sistema suporte a carga esperada e esteja seguro contra vulnerabilidades.
* **Ferramentas**: Apache JMeter (performance), OWASP ZAP (segurança).
* **Descrição**: Testes simulam usuários reais, verificando tempos de resposta, estabilidade sob carga e exposição a ataques comuns.

<a id="topico4"></a>

## 4. Tecnologias utilizadas

* **SonarQube / Sonar Scanner**
* **JUnit 5**
* **Spring Boot Test**
* **Banco de Dados H2**
* **pytest**
* **Jest**
* **React Testing Library**
* **Mock Service Worker (MSW)**
* **Apache JMeter**
* **OWASP ZAP**

## 5. Casos de teste (CTs) e documentação

Os Casos de teste (CTs) são essenciais para garantir que cada funcionalidade do sistema seja validada de forma consistente e repetível.

### Estrutura dos casos de teste

Cada CT deve conter:

* **Título claro e objetivo:** descrevendo a funcionalidade ou comportamento testado.
* **Pré-condições:** estado necessário do sistema ou dados antes do teste.
* **Passos para execução:** detalhamento sequencial das ações a realizar.
* **Resultado esperado:** o comportamento ou saída esperada que define o sucesso.
* **Critérios de aceitação:** condições para considerar o teste aprovado.

### Uso dos cards de tarefas

Para organização ágil, os CTs devem estar documentados de forma descritiva nos cards das tasks, incluindo:

* Descrição detalhada dos cenários de teste e critérios esperados.
* Links para documentos de especificação técnica ou layouts.
* Observações sobre dados mockados, ambientes ou ferramentas específicas.

Essa prática facilita o alinhamento entre desenvolvimento e QA, garantindo clareza e rastreabilidade desde a criação até a execução dos testes.

## 6. Integração com o processo DevOps

O fluxo de QA está totalmente integrado ao pipeline de **Integração Contínua (CI)** e **Entrega Contínua (CD)**, formando um ciclo de melhoria constante.

### 6.1. Fluxo operacional

1. **Commit & Build**
   - Todo push no repositório dispara o pipeline de build;
   - Execução automática de testes unitários e de integração;
   - Relatórios de cobertura enviados ao SonarQube.

2. **Validação QA**
   - Ambiente de QA é atualizado automaticamente com a nova build;
   - Testes automatizados e manuais são executados;
   - Logs e relatórios são integrados ao CI/CD e registrados nas tasks.

3. **Aprovação e deploy**
   - Caso o QA aprove, o pipeline segue para staging ou produção;
   - Métricas de performance e segurança são revisadas;
   - Falhas interrompem o deploy e geram notificações automáticas.

4. **Feedback contínuo**
   - Métricas de qualidade (bugs, vulnerabilidades, cobertura, performance) são revisadas semanalmente;
   - Ajustes no processo são feitos conforme as falhas detectadas.