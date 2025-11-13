# Processo de QA e DevOps – Fluxo, Indicadores e Aplicabilidade

## 1. Introdução

O QA serve pra garantir que ninguém solte bomba no ambiente de produção. Antes de qualquer coisa ser aprovada, tem que validar se a parada tá funcionando mesmo, seguindo padrões de código, evitando falhas críticas e garantindo que a experiência do usuário não vai virar pesadelo.

Esse projeto envolve várias camadas (ETL em Python, Backend em Spring Boot, Frontend em React) e precisa de uma esteira bem integrada pra cada parte falar com a outra sem dor de cabeça.

O processo que descrevemos aqui integra **Scrum** (gestão do projeto) com **DevOps/QA** (garantia de qualidade e entrega), garantindo que tudo sai certo do começo até o final. A **qualidade é responsabilidade de todos**: PO (prioriza requisitos), Scrum Master (gerencia fluxo), desenvolvedores (codificam com testes) e QA (valida tudo).

---

## 2. Aplicabilidade

### Realista para o time atual
Usa GitHub Projects + CI (GitHub Actions) e ferramentas gratuitas/leve (SonarQube, Jest/JUnit/pytest, JMeter, ZAP). Todas as atividades cabem nos papéis existentes (**PO, SM, Devs**) — sem necessidade de time QA separado dedicado.

### Reprodutível por leitura
Templates de PR, checklist de Definition of Done e a rastreabilidade requisito → PR/teste garantem que outra equipe consiga aplicar o processo só com o documento.

### Onboarding claro
Checklist de acesso + passos (planejar → codar → integrar → validar → deploy → monitorar) permite que um novo membro saiba onde olhar por indicadores, como abrir/fechar bugs e quais critérios bloqueiam deploy.

### Como o QA fica integrado
Qualidade é responsabilidade do time todo: **PO define critérios de aceite**, **devs implementam + escrevem testes**, **PRs exigem revisão e cobertura mínima**; validações manuais/exploratórias ocorrem antes da aprovação do PO/SM.

---

## 3. Fluxo Completo: Do Planejamento até Produção

O processo **não começa no commit**. Começa muito antes, no planejamento Scrum, envolvendo gestão de backlog, execução e monitoramento contínuo.

```mermaid
graph TD;
    Planejamento[📋 Planejamento / Backlog / Critérios de Aceite]
    Dev[👨‍💻 Desenvolvimento em Branch - tests + lint]
    PR[🔄 Pull Request / Code Review]
    CI[⚙️ CI: Build + SonarQube + Testes Automatizados]
    ValManual[👀 Validação Manual / Exploratório - QA/Dev/PO]
    PerfSec[⚡ Testes de Performance & Segurança]
    AprovaPO[✨ Aprovação PO / Release Decision]
    DeployProd[📊 Deploy em Produção]
    Monitor[📈 Monitoramento & Feedback]
    Backlog[🔄 Feed p/ Backlog - bugs/ajustes/priorizações]

    Planejamento --> Dev
    Dev --> PR
    PR --> CI
    CI --> ValManual
    ValManual --> PerfSec
    PerfSec --> AprovaPO
    AprovaPO --> DeployProd
    DeployProd --> Monitor
    Monitor --> Backlog
    Backlog --> Planejamento
```

---

## 4. Etapas Detalhadas

### 4.1 Planejamento (PO + Devs + SM)
PO prioriza backlog; histórias com **critérios de aceite prontos**. **Entrada do fluxo.**

- PO escreve histórias de usuário claras e define critérios de aceitação
- Sprint Planning: time seleciona tarefas pro Sprint Backlog (GitHub Projects)
- Daily Scrum: sincroniza progresso e remove bloqueios

### 4.2 Desenvolvimento (Devs)
**Branch por tarefa**; escrever **testes unitários**; seguir padrões (lint, pré-commit).

- Dev cria branch por feature
- Dev escreve testes unitários **antes** de codificar (TDD)
- Dev testa localmente: código funciona no ambiente dele

### 4.3 PR / Code Review com Rastreabilidade de Requisitos (Peer review)
**Revisão obrigatória por outro dev**; checar critérios de aceite e referência aos IDs de requisito. **Template de PR vincula mudanças ao requisito do PO.**

- Outro dev revisa: código tá limpo? Tem testes? Atende critérios de aceite?
- Dev comenta ou aprova
- Template de PR inclui ID do requisito (rastreabilidade requisito → PR → teste)
- PO tem visibilidade sobre o que está sendo implementado e validado

### 4.4 CI (Pipeline)
**Build, SonarQube (qualidade estática), testes automatizados (unit+integration)**. Falha = bloqueio do PR.

- GitHub Actions dispara automaticamente no merge
- Build compila o código
- SonarQube analisa: cobertura ≥ 40%, bugs críticos = 0, vulnerabilidades = 0
- Testes automatizados rodam (JUnit, Jest, pytest)
- **Se algo falha → pipeline bloqueada, dev corrige**

### 4.5 Validação Manual / Exploratório (Devs + PO, facilitado pelo SM)
**Validação funcional, UX e casos de uso reais**; registrar bugs em GitHub Issues com vínculo ao PR/requisito.

- QA/Dev/PO testam manualmente seguindo critérios de aceite
- Testes exploratórios: "E se clicar aqui?" "E se der erro?"
- Validação de layout, usabilidade, fluxo completo
- Se encontrar bug → abre issue no GitHub Projects, volta pra dev

### 4.6 Performance & Segurança (Ops/Devs)
**Testes de carga e scanner de vulnerabilidades**; reportar e corrigir antes da aprovação final.

- JMeter simula múltiplos usuários (carga)
- ZAP escaneia vulnerabilidades de segurança
- Critério: tempo de resposta < 2s, sem vulnerabilidades críticas
- Se falhar → issue aberta, dev investiga

### 4.7 Aprovação (PO)
**Se critérios de aceite e testes OK, PO autoriza release**.

- PO valida que feature atende requisitos
- SM facilita aprovação
- Feature aprovada pra produção

### 4.8 Deploy Prod (Ops/CI)
**Deploy automatizado com estratégia segura** (blue/green, canary, rollback).

- GitHub Actions faz deploy em produção
- Usuários finais acessam a feature
- Card move pra "Done" no GitHub Projects

### 4.9 Monitoramento & Feedback (Ops + Devs + PO)
**Métricas/alertas em produção → ajustes no backlog**.

- Logs coletados continuamente
- Erros detectados rapidinho
- Feedback volta pro backlog
- Sprint Review: valida resultado
- Sprint Retrospectiva: melhora processo

---

## 5. Camadas e Ferramentas

| Camada | Ferramenta | Responsável |
|--------|-----------|-----------|
| **ETL e banco** | pytest, dados mock, H2 | Dev |
| **Backend (Spring Boot)** | JUnit, Spring Test, H2 | Dev |
| **Frontend (React)** | Jest, React Testing Library, MSW | Dev |
| **Análise estática** | SonarQube | Pipeline (automático) |
| **Performance** | JMeter | QA/Dev/Ops |
| **Segurança** | OWASP ZAP | Pipeline (automático) |
| **Gestão de tarefas** | GitHub Projects (Kanban + Burndown) | PO, SM |
| **Pipeline CI/CD** | GitHub Actions | DevOps |

---

## 6. Indicadores Completos

### 6.1 Indicadores de Scrum e Planejamento

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Burndown da sprint | GitHub Projects | Completar backlog planejado até fim da sprint | SM |
| Velocidade (story points/sprint) | Histórico de sprints | Estável (média 3-5 sprints) | SM/PO |
| Taxa de sucesso das entregas | GitHub Projects | ≥ 90% tarefas completadas no prazo | SM |
| Lead Time & Cycle Time | GitHub Projects | Diminuir sprint a sprint | SM/Dev |

### 6.2 Indicadores do Product Owner (PO)

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Acuracidade do Backlog | Feedback do time | Prioridades alinhadas ao valor do negócio | PO |
| Taxa de conversão do backlog | GitHub Projects | % de itens que viraram features entregues | PO |
| Valor entregue | Métricas de uso / feedback | Aumentar adoção vs baseline | PO |
| Taxa de erro associada | Monitoramento produção | Diminuir sprint a sprint | PO |
| Satisfação do cliente | Feedback / NPS | Manter ou aumentar | PO |

### 6.3 Indicadores de Pull Request (PR) e Rastreabilidade

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Tamanho do PR | GitHub | PRs < 400 linhas | Dev |
| Lead Time do PR | GitHub | Merge em < 1 dia | Dev/SM |
| PR Flow Ratio | GitHub | Proporção equilibrada (abertos, revisão, fechados) | Dev |
| Maturity Ratio do PR | GitHub | ≥ 90% aprovados sem retrabalho | Dev |
| Rastreabilidade PR → Requisito | GitHub (template) | 100% PRs linkados a requisito | Dev/PO |
| Cobertura de requisitos | GitHub Issues + SonarQube | 100% requisitos com PR e testes | PO/Dev |

### 6.4 Indicadores de Qualidade de Código

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Cobertura de testes | SonarQube | ≥ 40% | Dev |
| Bugs críticos | SonarQube | 0 críticos | Dev |
| Vulnerabilidades críticas | SonarQube | 0 críticos | Dev |
| Code Smells | SonarQube | Diminuir sprint a sprint | Dev |
| Duplicação de código | SonarQube | < 3% | Dev |

### 6.5 Indicadores de Pipeline e Deploy

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Taxa de sucesso dos builds | GitHub Actions logs | ≥ 95% builds verdes | DevOps |
| Lead time de deploy (commit → prod) | GitHub Actions metrics | < 60 min | DevOps |
| Testes automatizados com sucesso | CI/CD | ≥ 95% passar | Dev |
| Flakiness dos testes | GitHub Actions | < 5% testes flaky | Dev |

### 6.6 Indicadores de QA e Validação

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Bugs por sprint (validação) | GitHub Issues | < 5 bugs críticos | QA |
| MTTR (tempo médio de correção) | GitHub Issues board | < 2 dias (bugs críticos) | QA/Dev |
| Taxa de defeitos escapando | Monitoramento produção | < 1 bug crítico/mês | QA |
| Taxa de rejeição em QA | GitHub Issues | < 10% PRs rejeitados | QA |

### 6.7 Indicadores de Performance e Segurança

| Indicador | Onde medir | Meta sugerida | Responsável |
|-----------|-----------|---|---|
| Tempo médio de resposta | JMeter / logs | < 2s (endpoints críticos) | Dev/DevOps |
| Taxa de sucesso de requisições | Logs/APM | ≥ 99.5% | Dev/DevOps |
| Incidentes em produção | Monitoramento/alertas | < 1 incidente crítico/mês | DevOps/Ops |
| Uptime do sistema | Monitoramento | ≥ 99.9% | DevOps/Ops |
| Vulnerabilidades encontradas (ZAP) | ZAP scanner | 0 críticas | Dev/Security |
| Tempo para resolver vulnerabilidade | GitHub Issues | < 1 dia (crítica) | Dev |

### 6.8 Observações sobre os Indicadores

- Comece com **metas moderadas** e vá ajustando com dados reais.
- Priorize indicadores que o **PO usa** (valor/uso, satisfação) + indicadores que **evitem risco** (vulnerabilidades críticas, incidentes em produção).
- Faça o **rastreamento requisito → PR → teste** (ex.: colocar o ID do requisito no template do PR) para evidenciar que a cobertura de requisitos existe.
- Cada sprint, analise os indicadores na retrospectiva e ajuste metas se necessário.
- **PO tem visibilidade total**: através de PRs linkcados, consegue ver quais requisitos foram implementados, testados e estão em produção.

---

## 7. Quem Faz o Quê? (Papéis e Responsabilidades)

| Papel | Responsabilidade |
|-------|------------------|
| **Product Owner (PO)** | Escrever requisitos claros, validar critérios de aceitação, garantir que features fazem sentido pro usuário, acompanhar valor entregue |
| **Scrum Master (SM)** | Garantir que o time segue o fluxo, remover bloqueios, facilitar comunicação entre papéis |
| **Desenvolvedor (Dev)** | Escrever código limpo, criar testes unitários, fazer code review, resolver bugs reportados, vincular PRs a requisitos |
| **QA (integrado no time)** | Testes manuais/exploratórios, validação de comportamento, performance e segurança, aprovação final |
| **DevOps/Ops** | Manter pipeline rodando, gerenciar ambientes, garantir logs e monitoramento, garantir segurança da infraestrutura |

---

## 8. Checklist de Onboarding para Novo Membro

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
- [ ] Entendi code review (revisar PR de colega)?
- [ ] Sei linkcar PR ao requisito do PO?

### Pipeline e DevOps
- [ ] Sou capaz de acessar GitHub Actions e ver build history?
- [ ] Entendo o que cada etapa da pipeline faz?
- [ ] Consegui acessar SonarQube e ler métricas?
- [ ] Entendo os critérios de bloqueio (40% cobertura, 0 bugs críticos)?

### QA e Testes Manuais
- [ ] Consigo testar manualmente seguindo critérios de aceitação?
- [ ] Sei como abrir issue de bug no GitHub Projects?
- [ ] Consegui simular um teste de performance básico (JMeter)?
- [ ] Entendo como validar um caso de teste?

### Monitoramento e Feedback
- [ ] Consigo acessar logs de produção?
- [ ] Entendo o que significa "tempo de resposta < 2s"?
- [ ] Sou capaz de identificar um erro em produção?

---

## 9. Observações Finais

Esse fluxo integra **Scrum** (gestão) + **DevOps** (automação) + **QA** (validação) de forma prática, onde:

- **Qualidade não é passo final**, é construída desde o começo (dev escreve testes)
- **Cada papel é responsável** por sua parte (PO especifica claro, dev testa, QA valida, DevOps monitora)
- **PO tem visibilidade total** via rastreabilidade requisito → PR → teste → deploy
- **Feedback é rápido** (bug encontrado hoje, corrigido amanhã)
- **Tudo é mensurável** (cobertura, tempo resposta, bugs por sprint)
- **Tudo é rastreável** (requisito → PR → teste → deploy)
- **Tudo é automatizado** (não depende de pessoa lembrar de fazer)

Se o processo tá funcionando bem, você vê:
- Poucos bugs escapando pra produção
- Deploy rápido (< 60 min)
- Time movendo cards rapidinho pro "Done"
- SonarQube mostrando cobertura crescente
- Requisitos sendo completamente rastreados de ponta a ponta
- Usuários satisfeitos

O importante é rodar liso na prática.
