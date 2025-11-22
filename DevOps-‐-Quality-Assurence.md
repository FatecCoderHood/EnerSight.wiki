# DevOps ‐ Quality Assurance

## 1. Introdução

O QA serve para garantir que ninguém solte código quebrado para produção. Antes de qualquer feature ser aprovada, é preciso validar se a parada tá funcionando mesmo, seguindo padrões de código, evitando falhas críticas e garantindo que a experiência do usuário não vire pesadelo.

Este projeto envolve várias camadas (ETL em Python, Backend em Spring Boot, Frontend em React) e precisa de uma esteira bem integrada pra cada parte falar com a outra sem dor de cabeça.

O processo que descrevemos aqui integra **Scrum** (gestão do projeto) com **DevOps/QA** (garantia de qualidade e entrega), garantindo que tudo sai certo do começo até o final. A **qualidade é responsabilidade de todos**: PO (prioriza requisitos), Scrum Master (gerencia fluxo), desenvolvedores (codificam com testes) e QA (valida tudo).

---

## 2. Aplicabilidade

### Realista para o time atual
Usa GitHub Projects + CI (GitHub Actions) e ferramentas gratuitas/leve (SonarQube, Jest/JUnit/pytest, JMeter, ZAP). Todas as atividades cabem nos papéis existentes (**PO, SM, Devs**) — sem necessidade de time QA separado dedicado. Coverage Gutters oferece feedback visual em tempo real durante desenvolvimento.

### Reprodutível por leitura
Templates de PR, checklist de Definition of Done e a rastreabilidade requisito → PR/teste garantem que outra equipe consiga aplicar o processo só com o documento.

### Onboarding claro
Checklist de acesso + passos (planejar → codar → integrar → validar → deploy → monitorar) permite que um novo membro saiba onde olhar por indicadores, como abrir/fechar bugs e quais critérios bloqueiam deploy.

### Como o QA fica integrado
Qualidade é responsabilidade do time todo: **PO define critérios de aceite**, **devs implementam + escrevem testes**, **PRs exigem revisão e cobertura mínima (40%)**; validações manuais/exploratórias ocorrem antes da aprovação do PO/SM. Merge automático ocorre quando pipeline passa (SonarQube + testes + cobertura ✅).

---

## 3. Etapas Detalhadas

### 3.1 Planejamento (PO + Devs + SM)
PO prioriza backlog; histórias com **critérios de aceite prontos**. **Entrada do fluxo.**

- PO escreve histórias de usuário claras e define critérios de aceitação testáveis
- Sprint Planning: time seleciona tarefas pro Sprint Backlog (GitHub Projects)
- Daily Scrum: sincroniza progresso e remove bloqueios
- Devs já identificam quais testes unitários serão necessários

### 3.2 Desenvolvimento (Devs)
**Branch por tarefa**; escrever **testes unitários** (TDD); seguir padrões (lint, pré-commit); usar **Coverage Gutters** para visualizar cobertura.

- Dev cria branch por feature
- Dev escreve testes unitários **antes** de codificar (TDD)
- Dev usa Coverage Gutters para verificar cobertura em tempo real (mínimo **40%**)
- Dev testa localmente: código funciona no ambiente dele
- Commit local com testes passando

### 3.3 PR / Code Review com Rastreabilidade de Requisitos (Peer review)
**Revisão obrigatória por outro dev**; checar critérios de aceite e referência aos IDs de requisito. **Template de PR vincula mudanças ao requisito do PO.**

- Outro dev revisa: código tá limpo? Tem testes? Cobertura ≥ 40%? Atende critérios de aceite?
- Dev comenta ou aprova
- Template de PR inclui ID do requisito (rastreabilidade requisito → PR → teste)
- PO tem visibilidade sobre o que está sendo implementado e validado
- **Merge bloqueado até:** ✅ 1+ aprovação, ✅ cobertura ≥ 40%, ✅ 0 bugs críticos, ✅ 0 vulns críticas

### 3.4 CI (Pipeline)
**Build, SonarQube (qualidade estática), testes automatizados (unit+integration)**. Se tudo passar → **merge automático**. Falha = bloqueio do PR.

- GitHub Actions dispara automaticamente no push do PR
- Build compila o código (Maven, npm, pip)
- SonarQube analisa: cobertura ≥ 40%, bugs críticos = 0, vulnerabilidades = 0
- Testes automatizados rodam (JUnit, Jest, pytest)
- **Se tudo passar → merge automático liberado**
- **Se algo falha → pipeline bloqueada, dev corrige**

### 3.5 Validação Manual / Exploratório (Devs + PO, facilitado pelo SM)
**Validação funcional, UX e casos de uso reais**; registrar bugs em GitHub Issues com vínculo ao PR/requisito.

- QA/Dev/PO testam manualmente em **staging** seguindo critérios de aceite
- Testes exploratórios: "E se clicar aqui?" "E se der erro?" "E se desligar internet?"
- Validação de layout, usabilidade, fluxo completo, casos extremos
- Se encontrar bug → abre issue no GitHub Projects, volta pra dev (nova branch, novo PR)

### 3.6 Performance & Segurança (Ops/Devs)
**Testes de carga e scanner de vulnerabilidades**; reportar e corrigir antes da aprovação final.

- JMeter simula múltiplos usuários (carga): 100+ usuários simultâneos
- ZAP escaneia vulnerabilidades de segurança (SQL Injection, XSS, CSRF, etc.)
- Critério: tempo de resposta < 2s, sem vulnerabilidades críticas
- Se falhar → issue aberta, dev investiga causa raiz, otimiza código/BD

### 3.7 Aprovação (PO)
**Se critérios de aceite e testes OK, PO autoriza release**.

- PO valida que feature atende requisitos (em staging)
- SM facilita aprovação, remove bloqueios
- Feature aprovada pra produção

### 3.8 Deploy Prod (Ops/CI)
**Deploy automatizado com estratégia segura** (blue/green, canary, rollback).

- GitHub Actions faz deploy em produção automaticamente
- Usuários finais acessam a feature
- Card move pra "Done" no GitHub Projects

### 3.9 Monitoramento & Feedback (Ops + Devs + PO)
**Métricas/alertas em produção → ajustes no backlog**.

- Logs coletados continuamente (APM, New Relic, ou similar)
- Erros detectados rapidinho (alertas em Slack/Teams)
- Taxa de erro < 1% nos primeiros 30 min
- Feedback volta pro backlog ou fix rápido em hotfix
- Sprint Review: valida resultado com stakeholders
- Sprint Retrospectiva: melhora processo QA/DevOps

---

## 4. Camadas e Ferramentas

| Camada | Ferramenta | Responsável | Momento |
|--------|-----------|-----------|---------|
| **ETL e banco** | pytest, dados mock, H2 | Dev | Local + CI |
| **Backend (Spring Boot)** | JUnit, Spring Test, H2 | Dev | Local + CI |
| **Frontend (React)** | Jest, React Testing Library, MSW | Dev | Local + CI |
| **Cobertura (IDE)** | Coverage Gutters | Dev | Local (tempo real) |
| **Análise estática** | SonarQube | Pipeline (automático) | CI |
| **Performance** | JMeter | QA/Dev/Ops | Pre-deploy |
| **Segurança** | OWASP ZAP | Pipeline (automático) | CI |
| **Gestão de tarefas** | GitHub Projects (Kanban + Burndown) | PO, SM | Todo dia |
| **Pipeline CI/CD** | GitHub Actions | DevOps | Automático |

---

## 5. Indicadores Completos

### 5.1 Indicadores de Scrum e Planejamento

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Burndown da sprint | GitHub Projects | Completar backlog planejado até fim da sprint | SM |
| Velocidade (story points/sprint) | Histórico de sprints | Estável (média 3-5 sprints) | SM/PO |
| Taxa de sucesso das entregas | GitHub Projects | ≥ 90% tarefas completadas no prazo | SM |
| Lead Time & Cycle Time | GitHub Projects | Diminuir sprint a sprint | SM/Dev |

### 5.2 Indicadores do Product Owner (PO)

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Acuracidade do Backlog | Feedback do time | Prioridades alinhadas ao valor do negócio | PO |
| Taxa de conversão do backlog | GitHub Projects | % de itens que viraram features entregues | PO |
| Valor entregue | Métricas de uso / feedback | Aumentar adoção vs baseline | PO |
| Taxa de erro associada | Monitoramento produção | Diminuir sprint a sprint | PO |
| Satisfação do cliente | Feedback / NPS | Manter ou aumentar | PO |

### 5.3 Indicadores de Pull Request (PR) e Rastreabilidade

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Tamanho do PR | GitHub | PRs < 400 linhas | Dev |
| Lead Time do PR | GitHub | Merge em < 1 dia | Dev/SM |
| PR Flow Ratio | GitHub | Proporção equilibrada (abertos, revisão, fechados) | Dev |
| Maturity Ratio do PR | GitHub | ≥ 90% aprovados sem retrabalho | Dev |
| Rastreabilidade PR → Requisito | GitHub (template) | 100% PRs linkados a requisito | Dev/PO |
| Cobertura de requisitos | GitHub Issues + SonarQube | 100% requisitos com PR e testes | PO/Dev |

### 5.4 Indicadores de Qualidade de Código

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| **Cobertura de testes** | SonarQube + Coverage Gutters | **≥ 40%** (bloqueador) | Dev |
| Bugs críticos | SonarQube | 0 críticos | Dev |
| Vulnerabilidades críticas | SonarQube + ZAP | 0 críticos | Dev |
| Code Smells | SonarQube | Diminuir sprint a sprint | Dev |
| Duplicação de código | SonarQube | < 3% | Dev |

### 5.5 Indicadores de Pipeline e Deploy

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Taxa de sucesso dos builds | GitHub Actions logs | ≥ 95% builds verdes | DevOps |
| Lead time de deploy (commit → prod) | GitHub Actions metrics | < 60 min | DevOps |
| **Merge automático após CI** | GitHub Actions | 100% PRs com merge automático se CI ✅ | Dev/DevOps |
| Testes automatizados com sucesso | CI/CD | ≥ 95% passar | Dev |
| Flakiness dos testes | GitHub Actions | < 5% testes flaky | Dev |

### 5.6 Indicadores de QA e Validação

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Bugs por sprint (validação) | GitHub Issues | < 5 bugs críticos | QA |
| MTTR (tempo médio de correção) | GitHub Issues board | < 2 dias (bugs críticos) | QA/Dev |
| Taxa de defeitos escapando | Monitoramento produção | < 1 bug crítico/mês | QA |
| Taxa de rejeição em QA | GitHub Issues | < 10% PRs rejeitados | QA |

### 5.7 Indicadores de Performance e Segurança

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Tempo médio de resposta | JMeter / logs | < 2s (endpoints críticos) | Dev/DevOps |
| Taxa de sucesso de requisições | Logs/APM | ≥ 99.5% | Dev/DevOps |
| Incidentes em produção | Monitoramento/alertas | < 1 incidente crítico/mês | DevOps/Ops |
| Uptime do sistema | Monitoramento | ≥ 99.9% | DevOps/Ops |
| Vulnerabilidades encontradas (ZAP) | ZAP scanner | 0 críticas | Dev/Security |
| Tempo para resolver vulnerabilidade | GitHub Issues | < 1 dia (crítica) | Dev |

### 5.8 Observações sobre os Indicadores

- Comece com **metas moderadas** e vá ajustando com dados reais.
- **Cobertura ≥ 40% é bloqueador:** nenhuma feature passa sem atingir esse mínimo (SonarQube + Coverage Gutters validam).
- **Merge automático** reduz bottleneck manual: se tudo passar no CI, merge acontece sozinho.
- **Priorize indicadores que o PO usa** (valor/uso, satisfação) + indicadores que **evitem risco** (vulnerabilidades críticas, incidentes em produção).
- Faça o **rastreamento requisito → PR → teste** (colocar o ID do requisito no template do PR) para evidenciar que a cobertura de requisitos existe.
- Cada sprint, analise os indicadores na retrospectiva e ajuste metas se necessário.
- **PO tem visibilidade total**: através de PRs linkados, consegue ver quais requisitos foram implementados, testados, cobertos (%) e estão em produção.

---

## 6. Quem Faz o Quê? (Papéis e Responsabilidades)

| Papel | Responsabilidade |
|-------|------------------|
| **Product Owner (PO)** | Escrever requisitos claros com critérios de aceite, validar critérios de aceitação em staging, garantir que features fazem sentido pro usuário, acompanhar valor entregue, acessar SonarQube para ver cobertura por requisito |
| **Scrum Master (SM)** | Garantir que o time segue o fluxo, remover bloqueios (PR travado? Issue fora de padrão?), facilitar comunicação entre papéis, garantir que backlog está priorizado |
| **Desenvolvedor (Dev)** | Escrever código limpo com testes unitários (TDD), usar Coverage Gutters para atingir ≥ 40%, fazer code review de colega, resolver bugs reportados, vincular PRs a requisitos no template, executar JMeter antes de deploy |
| **QA (integrado no time)** | Testes manuais/exploratórios em staging, validação de critérios de aceite, testes de performance (JMeter), testes de segurança (ZAP), abrir issues de bugs com rastreabilidade |
| **DevOps/Ops** | Manter pipeline CI/CD rodando 24/7, gerenciar ambientes (dev, staging, prod), garantir logs e monitoramento, alertas de erro, garantir segurança da infraestrutura, rollback se necessário |

---

## 7. Checklist de Onboarding para Novo Membro

### Scrum e Planejamento
- [ ] Entendi o que é Product Backlog e Sprint Backlog?
- [ ] Consegui acessar GitHub Projects e ver cards?
- [ ] Entendi como estimar em story points?
- [ ] Consigo mover cards de "To Do" → "In Progress" → "Done"?
- [ ] Participo do Daily Scrum?

### Desenvolvimento com Qualidade
- [ ] Tenho acesso ao repositório Git?
- [ ] Consigo criar branch e fazer PR?
- [ ] Consegui escrever um teste unitário (pytest/JUnit/Jest)?
- [ ] Consegui rodar testes localmente?
- [ ] Instalei **Coverage Gutters** no VS Code?
- [ ] Consigo ver cobertura em tempo real (verde = coberto, vermelho = não coberto)?
- [ ] Entendo que **40% de cobertura é obrigatório**?
- [ ] Entendi code review (revisar PR de colega)?
- [ ] Sei linkar PR ao requisito do PO no template?

### Pipeline e DevOps
- [ ] Sou capaz de acessar GitHub Actions e ver build history?
- [ ] Entendo o que cada etapa da pipeline faz?
- [ ] Consegui acessar SonarQube e ler métricas de cobertura?
- [ ] Entendo os critérios de bloqueio (40% cobertura, 0 bugs críticos, 0 vulns críticas)?
- [ ] Sou capaz de ativar o **merge automático** quando CI passa?

### QA e Testes Manuais
- [ ] Consigo testar manualmente seguindo critérios de aceitação?
- [ ] Sei como abrir issue de bug no GitHub Projects com rastreabilidade?
- [ ] Consegui rodar um teste de performance básico (JMeter)?
- [ ] Entendo como validar um caso de teste contra critérios de aceite?

### Monitoramento e Feedback
- [ ] Consigo acessar logs de produção?
- [ ] Entendo o que significa "tempo de resposta < 2s"?
- [ ] Sou capaz de identificar um erro em produção?
- [ ] Consigo abrir um hotfix se algo crítico quebrar?

---

## 8. Observações Finais

Esse fluxo integra **Scrum** (gestão) + **DevOps** (automação) + **QA** (validação) de forma prática, onde:

- **Qualidade não é passo final**, é construída desde o começo (dev escreve testes + Coverage Gutters fornece feedback)
- **Cada papel é responsável** por sua parte (PO especifica claro, dev testa, QA valida, DevOps monitora)
- **40% de cobertura é mínimo obrigatório** e validado automaticamente (SonarQube bloqueia merge)
- **Merge automático** reduz tempo entre código pronto e produção
- **PO tem visibilidade total** via rastreabilidade requisito → PR → teste → deploy → cobertura %
- **Feedback é rápido** (bug encontrado hoje, corrigido amanhã ou hotfix)
- **Tudo é mensurável** (cobertura, tempo resposta, bugs por sprint, uptime)
- **Tudo é rastreável** (requisito → PR → teste → deploy)
- **Tudo é automatizado** (não depende de pessoa lembrar de fazer)

Se o processo tá funcionando bem, você vê:

- Poucos bugs escapando pra produção (< 1 crítico/mês)
- Deploy rápido (< 60 min commit → prod)
- Time movendo cards rapidinho pro "Done" (lead time curto)
- SonarQube mostrando cobertura crescente (≥ 40%)
- Requisitos sendo completamente rastreados de ponta a ponta (100% linkados)
- **Coverage Gutters sendo usado diariamente** por devs durante desenvolvimento
- **Merge automático** acontecendo naturalmente quando CI passa
- Usuários satisfeitos com features entregues

**O importante é rodar liso na prática.** Comece com esses processos e vá ajustando conforme a equipe aprende.

