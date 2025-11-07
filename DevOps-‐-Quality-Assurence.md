# Processo de QA e DevOps – Fluxo, Indicadores e Aplicabilidade

## 1. Introdução – Por que existe esse QA?
O QA serve pra garantir que ninguém solte bomba no ambiente de produção. Antes de qualquer coisa ser aprovada, tem que validar se a parada tá funcionando mesmo, seguindo padrões de código, evitando falhas críticas e garantindo que a experiência do usuário não vai virar pesadelo.

Esse projeto envolve várias camadas (ETL em Python, Backend em Spring Boot, Frontend em React) e precisa de uma esteira bem integrada pra cada parte falar com a outra sem dor de cabeça.

## 2. Como o processo funciona na prática
O QA não vive só de teoria: tem três pilares centrais aqui – análise estática, testes automatizados/manuais e validação de performance e segurança.

### Etapas principais
- **Análise estática de código:** SonarQube/Sonar Scanner pega possíveis bugs, code smells, problemas de segurança.
- **Testes automatizados:** Cada push dispara o pipeline que já roda teste unitário, integração e coleta cobertura.
- **Testes manuais/exploratórios:** Quando a automação passa, QA vai testar fluxo real, simula uns cenários zoados, testa layout, usabilidade, etc.
- **Testes de performance e segurança:** JMeter e ZAP garantem que o sistema aguenta o tranco e não tem brechas.

Ambiente de QA isolado sempre, pra não ferrar ninguém.

## 3. Camadas e ferramentas
- **ETL e banco:** pytest, dados mock, H2.
- **Backend (Spring Boot):** JUnit, Spring Test, H2.
- **Frontend (React):** Jest, React Testing Library, MSW.
- **Análise estática:** SonarQube.
- **Performance:** JMeter.
- **Segurança:** OWASP ZAP.

## 4. Estrutura do fluxo DevOps – passo a passo

```mermaid
graph TD;
    Commit[Commit do Dev]
    Build[Build e Análise SonarQube]
    Testes[Testes Automatizados]
    DeployQA[Deploy automático no QA]
    ValidManual[Validação Manual QA]
    PerfSeg[Teste de Performance/Security]
    AprovaProd[Aprovação QA → Deploy Produção]
    Monitora[Monitoramento/Feedback]
    
    Commit --> Build
    Build --> Testes
    Testes --> DeployQA
    DeployQA --> ValidManual
    ValidManual --> PerfSeg
    PerfSeg --> AprovaProd
    AprovaProd --> Monitora
```

### O que rola em cada etapa
- **Commit & Build:** Push no git inicia build/pipeline. Teste unitário/integração roda, cobertura é coletada, SonarQube avalia padrão.
- **Testes Automatizados:** Passou na análise? Testes rodam (JUnit, Jest, etc). Falhou = pipeline bloqueado.
- **Deploy no QA:** Se passar tudo, deploy automático no ambiente isolado pra galera do QA.
- **Validação Manual:** QA faz check rodando manual, vê se o sistema tá ok pro usuário final.
- **Performance/Security:** JMeter simula usuários, ZAP escaneia por brechas.
- **Aprovação pra Produção:** QA aprova? Deploy segue pra prod (com último review/manual se necessário).
- **Monitoramento/Feedback:** Pós-deploy, tudo monitorado. Qualquer zica volta pro backlog pra ajuste.

## 5. Quem faz o quê? (Papéis e responsabilidades)
- **Dev:** Codar, subir testes, resolver bug avisado pelo QA/CI.
- **QA:** Testa manual, valida caso de teste, abre bug no board/corrige dados de teste, aprova staging/prod.
- **Pipeline:** Roda build/teste, envia relatório (código, bugs, cobertura, etc).
- **Ops:** Monitora ambiente, faz rollback/redeploy caso seja necessário.

## 6. Indicadores (e onde entram no fluxo)
| Fase do Processo           | Indicador                         | Ferramenta           | Critério de Sucesso             | Se deu ruim...                    |
|---------------------------|-----------------------------------|----------------------|-------------------------------|------------------------------------|
| Build/Análise Estática    | Cobertura de Testes               | SonarQube            | ≥ 40%                          | Pipeline bloqueado                 |
| Build/Análise Estática    | Bugs/Vulnerabilidades             | SonarQube            | 0 críticos                     | Pipeline bloqueado                 |
| Testes Automatizados      | Sucesso das Builds                | CI/CD                | 95%+ builds passam             | Revisar/de-flake nos testes        |
| Deploy QA                 | Lead Time de Deploy               | CI/CD                | < 15 min                       | Investigar pipeline                |
| Validação Manual          | Bugs por Sprint                   | Board de Tasks       | < 5 bugs críticos              | Analisar falha/desenvolvimento     |
| Validação Manual          | Tempo Médio de Correção           | Board de Tasks       | < 2 dias                       | Priorizar bug                      |
| Performance               | Tempo de Resposta                 | JMeter/logs          | < 2s                           | Investigar/otimizar                |
| Produção                  | Falhas em Produção                | Monitoração/logs     | < 1/mês                        | Post-mortem/ajuste processo        |

## 7. Como acompanhar os indicadores
- **Cobertura/Bugs/Vulns:** SonarQube mostra tudo no dashboard.
- **Sucesso das builds/Lead time:** CI/CD exporta logs, dá pra checar históricos.
- **Bugs por sprint, tempo médio de correção:** Jira/Trello é o termômetro, cada issue/documentação do bug conta.
- **Performance/Disponibilidade:** JMeter, logs, Prometheus, Grafana – tudo plugado.

## 8. Por que esse fluxo é aplicável e replicável?
- É realista pro time (usa só ferramenta disponível/grátis, cobre o essencial e não trava entrega por burocracia).
- Tá tão documentado que se outro time pegar, só seguir as seções e já consegue replicar.
- Onboarding é tranquilo: nova pessoa já sabe como conferir cada etapa, onde olhar indicador e como propor melhoria.

## 9. Checklist rápido pra onboarding
- [ ] Tem acesso ao repo, SonarQube, CI/CD e board de tasks?
- [ ] Leu fluxo operacional e critérios de bloqueio?
- [ ] Sabe onde ver cada indicador?
- [ ] Já fez validação manual/exploratória simulando bug?
- [ ] Sabe onde criar/encerrar bug/issue?

## 10. Observações finais
Esse fluxo foi pensado pra ser realmente útil, não só enfeite de documentação. Se algo não ficou claro ou faltar algum indicador, é só apontar – o importante é rodar liso na prática.