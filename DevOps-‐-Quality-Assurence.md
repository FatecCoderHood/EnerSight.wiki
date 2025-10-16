# 🚀 Processo de DevOps para Quality Assurance (QA)

<p align="center">
  <a href="#mapeamento-fluxo-qa">📊 Fluxo QA</a> •
  <a href="#criterios-aprovacao-rejeicao">✅ Critérios</a> •
  <a href="#responsabilidades-etapas">👥 Responsabilidades</a> •
  <a href="#quality-gates">🔒 Quality Gates</a> •
  <a href="#pipeline-automacao">🔄 Pipeline</a> •
  <a href="#ferramentas-tecnologias">🛠 Ferramentas</a> •
  <a href="#metricas-monitoramento">📈 Métricas</a> •
  <a href="#implementacao">🎯 Implementação</a>
</p>

---

## 🎯 Definição do Processo

Este documento define o **processo de DevOps voltado à etapa de Quality Assurance (QA)**, garantindo **integração contínua com práticas de teste, validação automatizada e padronização das entregas** em ambiente de qualidade antes da liberação para produção.

### 🎨 Visão Geral do Processo

No contexto DevOps, **Quality Assurance (QA)** não é uma função isolada executada ao final do processo de desenvolvimento, mas sim uma **responsabilidade compartilhada e integrada** em todas as fases do pipeline de entrega contínua. O QA em DevOps promove uma cultura onde a **qualidade é construída no produto desde o início**, não apenas verificada no final.

| Aspecto | QA Tradicional | QA DevOps |
|---------|----------------|--------------|
| **Momento** | Final do desenvolvimento | Contínuo, desde o planejamento |
| **Responsabilidade** | Exclusiva do time de QA | Compartilhada entre Dev, QA e Ops |
| **Tipos de Teste** | Manual, isolado | Automatizado, integrado |
| **Feedback** | Tardio, em lotes | Imediato, contínuo |
| **Ambientes** | Separados e específicos | Idênticos à produção |
| **Foco** | Encontrar defeitos | Prevenir defeitos |

---

## 📊 Mapeamento do Fluxo Atual de QA <a id="mapeamento-fluxo-qa"></a>

### 🔍 Estado Atual Identificado

#### Ferramentas Utilizadas
- **CI**: SonarQube para análise estática de código
- **Testes**: JUnit para testes unitários e Postman para testes de integração  

#### Atividades Atuais
- ✅ Monitoramento e feedback contínuo durante sprint reviews
- ✅ Validação de infraestrutura como código (IaC)
- ✅ Garantia de qualidade no pipeline CI/CD
- ✅ Execução de testes de segurança automatizados
- ✅ Conformidade com normas e regulamentações

### ⚠️ Gaps Identificados no Estado Atual

#### Deficiências do Processo
1. **Falta de Quality Gates definidos** no pipeline CI/CD
2. **Ausência de critérios claros de aprovação/rejeição** para builds
3. **Processo de QA não formalizado** em todas as etapas do desenvolvimento
4. **Integração limitada** entre desenvolvimento, QA e operações
5. **Métricas de qualidade não padronizadas**

#### 🎯 Pontos de Melhoria
- ✨ Implementar gates de qualidade automatizados
- ✨ Definir critérios objetivos para aprovação de builds
- ✨ Formalizar responsabilidades de cada papel no processo
- ✨ Integrar testes em todas as fases do pipeline
- ✨ Estabelecer métricas e KPIs de qualidade

---

## ✅ Critérios de Aprovação e Rejeição para Builds em QA <a id="criterios-aprovacao-rejeicao"></a>

### 🔒 Quality Gates Propostos <a id="quality-gates"></a>

#### Stage 1: Commit/Code Review
**Critérios de Aprovação:**
- ✅ Análise estática do SonarQube passa com quality gate "A"
- ✅ Cobertura de código ≥ 80%
- ✅ Zero vulnerabilidades críticas ou altas
- ✅ Complexidade ciclomática ≤ 10 por método
- ✅ Duplicação de código ≤ 3%
- ✅ Code review aprovado por pelo menos 1 desenvolvedor

**Critérios de Rejeição:**
- ❌ Quality gate do SonarQube falha (rating B, C, D ou E)
- ❌ Cobertura de código < 80%
- ❌ Presença de vulnerabilidades críticas ou altas
- ❌ Bugs bloqueantes não resolvidos
- ❌ Violações de padrões de código não corrigidas

#### Stage 2: Build e Testes Unitários
**Critérios de Aprovação:**
- ✅ Build compilado com sucesso
- ✅ 100% dos testes unitários passando
- ✅ Tempo de execução dos testes ≤ 10 minutos
- ✅ Cobertura de testes unitários ≥ 85%
- ✅ Zero falhas de memória ou vazamentos

**Critérios de Rejeição:**
- ❌ Falha na compilação
- ❌ Qualquer teste unitário falhando
- ❌ Tempo de execução > 15 minutos
- ❌ Cobertura < 80%
- ❌ Erros de memory leak detectados

#### Stage 3: Testes de Integração
**Critérios de Aprovação:**
- ✅ 100% dos testes de integração passando
- ✅ APIs respondem com latência ≤ 200ms
- ✅ Testes de banco de dados executados com sucesso
- ✅ Validação de contratos de API (Swagger/OpenAPI)
- ✅ Testes de conectividade com sistemas externos

**Critérios de Rejeição:**
- ❌ Qualquer teste de integração falhando
- ❌ Latência de API > 500ms
- ❌ Falhas de conectividade com banco de dados
- ❌ Contratos de API quebrados
- ❌ Timeouts em integrações externas

#### Stage 4: Testes de Segurança
**Critérios de Aprovação:**
- ✅ Scan de dependências sem vulnerabilidades críticas
- ✅ Análise DAST sem falhas de segurança altas
- ✅ Validação de autenticação e autorização
- ✅ Certificados SSL válidos e atualizados

**Critérios de Rejeição:**
- ❌ Vulnerabilidades críticas não corrigidas
- ❌ Falhas de autenticação/autorização
- ❌ Certificados SSL expirados ou inválidos
- ❌ Exposição de dados sensíveis

#### Stage 5: Testes End-to-End (E2E)
**Critérios de Aprovação:**
- ✅ 100% dos cenários críticos de negócio passando
- ✅ Funcionalidades de dashboard funcionando corretamente
- ✅ Integração com Jira
- ✅ Performance dentro dos parâmetros aceitáveis

**Critérios de Rejeição:**
- ❌ Falha em qualquer cenário crítico
- ❌ Dashboard não exibindo dados corretos
- ❌ Problemas na integração com Jira
- ❌ Performance degradada significativamente

### ⏰ Processo de Aprovação Manual

#### Cenários que Requerem Aprovação Manual
1. **Hotfixes em produção**
2. **Releases com mudanças arquiteturais significativas**
3. **Deploy em ambiente de produção**
4. **Rollback de versões**

#### Responsáveis por Aprovação
- **Scrum Master**: Aprovações técnicas e processuais
- **Developer**: Aprovações técnicas e de implementação
- **Product Owner**: Aprovações de negócio e funcionalidades

---

## 👥 Responsabilidades e Etapas do Processo <a id="responsabilidades-etapas"></a>

### 🎭 Papéis e Responsabilidades

#### 💻 Developer
**Responsabilidades:**
- Escrever código seguindo padrões de qualidade
- Implementar testes unitários e de integração
- Corrigir bugs reportados
- Participar de code reviews
- Manter cobertura de código adequada
- Apoiar o Product Owner e o Scrum Master nas decisões técnicas

**Atividades no Pipeline:**
- Commit de código com testes
- Code review de pares
- Correção de issues do SonarQube
- Suporte na investigação de falhas
- Aprovação técnica das entregas

#### 🎯 Product Owner
**Responsabilidades:**
- Definir prioridades e critérios de aceite
- Validar entregas com base no valor de negócio
- Garantir que as funcionalidades atendam às necessidades do usuário
- Manter o backlog organizado e priorizado
- Aprovar releases do ponto de vista funcional

**Atividades no Pipeline:**
- Definição de critérios de aceite
- Validação funcional após testes
- Aprovação final para release

#### 🧭 Scrum Master
**Responsabilidades:**
- Garantir que o processo de desenvolvimento siga as boas práticas
- Facilitar a comunicação entre os membros do time
- Remover impedimentos
- Acompanhar métricas do processo e qualidade
- Apoiar na melhoria contínua do pipeline

**Atividades no Pipeline:**
- Acompanhamento de qualidade e performance
- Monitoramento do processo e cumprimento das etapas
- Apoio no controle de qualidade e revisões finais

### 🔄 Etapas Detalhadas do Processo

#### Etapa 1: Planejamento (Planning) 📋
**Responsável**: Product Owner, Scrum Master, Developers

**Atividades:**
1. Definição de critérios de aceite para user stories
2. Planejamento de testes e validações
3. Estimativa de esforço técnico
4. Definição de prioridades de entrega

**Entregáveis:**
- Critérios de aceite documentados
- Plano de execução do sprint

#### Etapa 2: Desenvolvimento (Development) 💻
**Responsável**: Developers

**Atividades:**
1. Implementação de código e testes unitários
2. Code review com foco em qualidade
3. Correção de issues identificadas
4. Execução de testes automatizados

**Quality Gates:**
- Análise estática de código (SonarQube)
- Cobertura de código mínima
- Testes unitários passando

#### Etapa 3: Teste e Validação (Testing) 🧪
**Responsável**: Developers e Product Owner

**Atividades:**
1. Execução de testes integrados e de aceitação
2. Verificação de critérios de aceite
3. Correção de falhas encontradas
4. Aprovação funcional das features

**Quality Gates:**
- Testes automatizados passando
- Critérios de aceite validados
- Zero bugs críticos

#### Etapa 4: Release e Monitoramento (Release & Monitoring) 🚀
**Responsável**: Developers e Scrum Master

**Atividades:**
1. Deploy do ambiente (manual ou automatizado)
2. Testes de smoke pós-deploy
3. Monitoramento básico do sistema
4. Feedback e registro de melhorias

**Quality Gates:**
- Deploy bem-sucedido
- Smoke tests passando
- Sistema estável e funcional

---

## 🛠 Ferramentas e Tecnologias <a id="ferramentas-tecnologias"></a>

### 🧰 Stack Tecnológico

#### Frontend (React)
| Categoria | Ferramenta | Propósito |
|-----------|------------|----------|
| **Unit Testing** | Jest | Framework de testes para JavaScript |
| **Component Testing** | React Testing Library | Testes de componentes React |
| **E2E Testing** | Cypress | Testes end-to-end em browser |
| **Mocking** | Jest + MSW | Mock de APIs e serviços |
| **Code Quality** | ESLint + Prettier | Linting e formatação |
| **Coverage** | Jest Coverage | Cobertura de testes |

#### Backend (Spring Boot)
| Categoria | Ferramenta | Propósito |
|-----------|------------|----------|
| **Unit Testing** | JUnit 5 | Framework de testes para Java |
| **Mocking** | Mockito | Framework de mocking |
| **Integration Testing** | Spring Boot Test | Testes de integração |
| **API Testing** | TestContainers | Testes com containers reais |
| **Database Testing** | TestContainers | Containers PostgreSQL para testes |
| **Performance** | JMeter | Testes de performance |

#### CI/CD e Qualidade
| Categoria | Ferramenta | Propósito |
|-----------|------------|----------|
| **Code Quality** | SonarQube | Análise estática de código |
| **Security** | OWASP ZAP | Testes de segurança |
| **Documentation** | Swagger | Documentação de API |
| **Monitoring** | Grafana + Prometheus | Monitoramento de métricas |

### ⚙️ Configuração de Quality Gates

#### SonarQube Quality Gate - "Standards"
```yaml
conditions:
  - metric: "coverage"
    operator: "GREATER_THAN"
    threshold: 80
    
  - metric: "duplicated_lines_density"
    operator: "LESS_THAN"
    threshold: 3
    
  - metric: "bugs"
    operator: "EQUALS"
    threshold: 0
    
  - metric: "vulnerabilities"
    operator: "EQUALS"
    threshold: 0
    
  - metric: "code_smells"
    operator: "LESS_THAN"
    threshold: 5
```

---

## 🔄 Pipeline CI/CD e Automação <a id="pipeline-automacao"></a>

### 🚀 Pipeline Proposto

```yaml
name: QA Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  quality-gate-1-static-analysis:
    name: "QG1: Static Analysis"
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
        
      - name: SonarQube Analysis
        uses: sonarqube-quality-gate-action@master
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}

  quality-gate-2-unit-tests:
    name: "QG2: Unit Tests"
    needs: quality-gate-1-static-analysis
    runs-on: ubuntu-latest
    steps:
      - name: Frontend Unit Tests
        run: |
          cd frontend
          npm test -- --coverage --watchAll=false
          
      - name: Backend Unit Tests
        run: |
          cd backend
          mvn test jacoco:report

  quality-gate-3-integration-tests:
    name: "QG3: Integration Tests"
    needs: quality-gate-2-unit-tests
    services:
      postgres:
        image: postgres:13
        env:
          POSTGRES_PASSWORD: test
    steps:
      - name: API Integration Tests
        run: mvn test -Dspring.profiles.active=integration

  quality-gate-4-security-tests:
    name: "QG4: Security Tests"
    needs: quality-gate-3-integration-tests
    steps:
      - name: Security Scan
        run: ./scripts/security-scan.sh

  quality-gate-5-e2e-tests:
    name: "QG5: E2E Tests"
    needs: quality-gate-4-security-tests
    steps:
      - name: Run Cypress Tests
        uses: cypress-io/github-action@v4
        with:
          wait-on: 'http://localhost:3000'

  deploy-production:
    name: "Deploy to Production"
    needs: quality-gate-5-e2e-tests
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - name: Deploy
        run: ./scripts/deploy-production.sh
        
      - name: Post-Deploy Smoke Tests
        run: ./scripts/smoke-tests.sh
```

### 🧪 Estratégias de Teste

#### Pirâmide de Testes
```
     /\
    /  \  E2E Tests (Poucos)
   /____\
  /      \
 / Integration \ (Moderados)
/______________\
\              /
 \ Unit Tests / (Muitos)
  \__________/
```

#### Test-Driven Development (TDD)
1. **Escrever o teste** (Red) - Teste falhando
2. **Implementar funcionalidade** (Green) - Teste passando
3. **Refatorar código** (Refactor) - Melhorar qualidade

#### Shift Left Testing
- Escrever testes **antes** ou **durante** o desenvolvimento
- Incluir testes nos **critérios de aceite**
- Automatizar testes desde o **primeiro commit**
- Executar testes **localmente** antes do push

---

## 📈 Métricas e Monitoramento <a id="metricas-monitoramento"></a>

### 📊 Métricas de Qualidade (KPIs)

#### Métricas de Pipeline
| Métrica | Target | Descrição | Frequência |
|---------|--------|-----------|------------|
| **Build Success Rate** | ≥ 95% | % de builds bem-sucedidos | Diária |
| **Test Pass Rate** | ≥ 98% | % de testes passando | Por build |
| **Mean Time to Feedback** | ≤ 10 min | Tempo médio para feedback do pipeline | Por build |
| **Mean Time to Recovery** | ≤ 1 hora | Tempo médio para resolver falhas | Por incidente |
| **Deployment Frequency** | Diária | Frequência de deploys bem-sucedidos | Semanal |

#### Métricas de Código
| Métrica | Target | Descrição | Frequência |
|---------|--------|-----------|------------|
| **Code Coverage** | ≥ 80% | Cobertura de testes unitários | Por commit |
| **Technical Debt** | ≤ 8 horas | Tempo estimado para resolver debt | Semanal |
| **Duplicated Lines** | ≤ 3% | % de linhas duplicadas | Por análise |
| **Cyclomatic Complexity** | ≤ 10 | Complexidade média por método | Por análise |
| **Security Vulnerabilities** | 0 críticas | Número de vulnerabilidades não resolvidas | Diária |

#### Métricas de Qualidade de Produto
| Métrica | Target | Descrição | Frequência |
|---------|--------|-----------|------------|
| **Bug Escape Rate** | ≤ 2% | % de bugs encontrados em produção | Sprint |
| **Customer Satisfaction** | ≥ 4.5/5 | Avaliação de satisfação do cliente | Por sprint |
| **Mean Time to Resolution** | ≤ 4 horas | Tempo médio para resolver bugs de produção | Por bug |
| **Feature Adoption Rate** | ≥ 70% | % de usuários usando novas features | Mensal |

### 🎯 Dashboard de Monitoramento

#### Dashboard QA em Tempo Real
- **Status atual de todos os quality gates**
- **Métricas de cobertura de código**
- **Número de testes executados por categoria**
- **Tempo de execução do pipeline**
- **Histórico de builds e deploys**

#### 🚨 Alertas Automáticos
- **Quality gate falhando**
- **Cobertura baixa**
- **Build quebrado**
- **Deploy com falha**
- **Vulnerabilidade crítica**

---

## 🎯 Implementação e Próximos Passos <a id="implementacao"></a>

### 📅 Plano de Implementação

#### Fase 1: Fundação ⭐
- [ ] Configurar SonarQube com quality gates customizados
- [ ] Implementar testes unitários básicos (Frontend/Backend)
- [ ] Configurar pipeline básico de CI com 3 quality gates
- [ ] Treinar equipe nos novos processos

#### Fase 2: Integração 🔗
- [ ] Implementar testes de integração com TestContainers
- [ ] Configurar testes E2E com Cypress
- [ ] Integrar testes de segurança automatizados
- [ ] Implementar métricas e dashboard básico

#### Fase 3: Otimização ⚡
- [ ] Configurar testes de performance
- [ ] Implementar monitoramento avançado
- [ ] Otimizar pipeline para execução paralela
- [ ] Configurar alertas automáticos

### ✅ Critérios de Sucesso da Implementação

#### Objetivos Quantitativos
- **95%** de builds passando por todos os quality gates
- **80%** de cobertura de código mantida consistentemente
- **≤ 10 minutos** de tempo médio de feedback do pipeline
- **Zero** vulnerabilidades críticas em produção
- **≤ 2%** de bug escape rate

#### Objetivos Qualitativos
- Processo de QA totalmente documentado e seguido pela equipe
- Culture shift: qualidade como responsabilidade de todos
- Feedback contínuo e melhoria dos processos
- Integração total entre Dev, QA e Ops
- Confiança da equipe no processo automatizado
  
---

## 📋 Checklist de QA para Pull Requests

- [ ] **Code Review**
  - [ ] Código segue padrões de qualidade
  - [ ] Testes unitários implementados
  - [ ] Cobertura de código mantida
  
- [ ] **Automated Tests**
  - [ ] Todos os testes passando
  - [ ] Sem regressões detectadas
  - [ ] Performance mantida
  
- [ ] **Quality Gates**
  - [ ] SonarQube Quality Gate passou
  - [ ] Sem vulnerabilidades críticas
  - [ ] Technical Debt não aumentou

- [ ] **Documentation**
  - [ ] Testes documentados
  - [ ] Cenários de teste atualizados
  - [ ] README atualizado se necessário

---

## 📚 Recursos Adicionais

### Documentação Oficial
- [Jest Documentation](https://jestjs.io/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Cypress Documentation](https://docs.cypress.io/)
- [Spring Boot Testing](https://spring.io/guides/gs/testing-web/)
- [TestContainers](https://www.testcontainers.org/)

### Ferramentas Úteis
- [SonarQube](https://www.sonarqube.org/)
- [OWASP ZAP](https://owasp.org/www-project-zap/)
- [JMeter](https://jmeter.apache.org/)
- [Swagger/OpenAPI](https://swagger.io/)

---
