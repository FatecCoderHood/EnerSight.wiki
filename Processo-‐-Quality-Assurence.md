# Processo – Quality Assurance

## Introdução

Este documento descreve a função **Quality Assurance (QA)** dentro da Dimensão de **Processo** da **Equipe Neo Horizon**. O QA é responsável por garantir que o código, testes e entregas sigam padrões de qualidade, cobertura mínima e validações automatizadas/manuais antes de qualquer feature chegar à produção. A qualidade é responsabilidade compartilhada: **PO define critérios de aceite**, **devs implementam + escrevem testes**, **PRs exigem revisão e cobertura**, e **QA/validadores garantem que nada quebrado sai para produção**.

---

## 1. Fluxo de Trabalho

### 1.1 Descrição Geral

O fluxo de QA é integrado ao ciclo Scrum completo, desde o levantamento de requisitos até o monitoramento em produção. Cada etapa possui validações automatizadas (pipeline CI com SonarQube e testes) e manuais (validação de critérios de aceite, testes exploratórios).

**Etapas principais:**

1. **Levantamento de Requisitos**  
   PO escreve histórias de usuário com **critérios de aceite claros e testáveis**. Cada critério deve ser objetivo e mensurável.

2. **Planejamento (Sprint Planning)**  
   Time seleciona tarefas com estimativas de story points. **Devs já identificam** quais testes unitários serão necessários.

3. **Desenvolvimento (Devs)**  
   - Dev cria branch por feature
   - **TDD (Test-Driven Development):** escreve testes unitários **antes** do código
   - Testa localmente usando **Coverage Gutters** para visualizar cobertura em tempo real (mínimo **40%** obrigatório)
   - Commit + Push

4. **Pull Request (PR) com Code Review**  
   - Dev abre PR com **template vinculando ID do requisito** (rastreabilidade)
   - Outro dev revisa: código limpo? Testes OK? Atende critérios de aceite?
   - **Merge não é permitido até:**
     - ✅ Pelo menos 1 aprovação de colega
     - ✅ Cobertura de testes ≥ 40% (validado por SonarQube)
     - ✅ 0 bugs críticos
     - ✅ 0 vulnerabilidades críticas

5. **Pipeline CI (GitHub Actions)**  
   Automaticamente disparada no push do PR:
   - Build compila o código
   - SonarQube analisa qualidade estática + cobertura
   - Testes automatizados rodam (JUnit, Jest, pytest)
   - Se **tudo passar** → **merge automático** liberado
   - Se **algo falhar** → PR bloqueado, dev corrige

6. **Validação Manual / Exploratória**  
   - QA/Dev/PO testam manualmente em staging seguindo **critérios de aceite**
   - Testes exploratórios: fluxo completo, casos extremos, UX
   - Se encontrar bug → abre issue vinculada ao PR, volta para dev

7. **Performance & Segurança**  
   - JMeter simula carga: tempo de resposta < 2s
   - ZAP scanner: 0 vulnerabilidades críticas
   - Se falhar → issue aberta, dev investiga

8. **Aprovação Final (PO)**  
   - PO valida que feature atende requisitos
   - Aprova para deploy em produção

9. **Deploy Prod (CI Automatizado)**  
   - GitHub Actions faz deploy em produção
   - Card move para "Done"

10. **Monitoramento & Feedback**  
    - Logs coletados continuamente
    - Alertas em tempo real para erros
    - Bugs encontrados → novo ciclo (Sprint seguinte ou hotfix)
    - Sprint Review + Retrospectiva: valida resultado e melhora processo

### 1.2 Fluxo Visual
---
<img width="1008" height="657" alt="image" src="https://github.com/user-attachments/assets/1142e8e9-3588-4e58-8f3a-fd7966caa5b4" />


---

## 2. Tecnologias

### 2.1 Descrição

As ferramentas de QA abrangem **testes automatizados**, **análise estática de código**, **performance**, **segurança** e **gestão de tarefas**. Cada ferramenta se integra à pipeline CI/CD para garantir que apenas código validado chegue à produção.

### 2.2 Finalidade

| Ferramenta | Camada | Finalidade | Responsável |
|-----------|--------|-----------|-----------|
| **JUnit** | Backend (Spring Boot) | Testes unitários automáticos | Dev |
| **Jest** | Frontend (React) | Testes unitários + snapshot | Dev |
| **pytest** | ETL (Python) | Testes unitários + dados mock | Dev |
| **Spring Test + H2** | Backend | Testes de integração com BD em memória | Dev |
| **React Testing Library** | Frontend | Testes de componentes + interação | Dev |
| **MSW (Mock Service Worker)** | Frontend | Mock de APIs para testes isolados | Dev |
| **Coverage Gutters** | IDE (VS Code) | Visualização de cobertura em tempo real | Dev |
| **SonarQube** | CI (Pipeline) | Análise estática + cobertura + bugs/vulns | Pipeline (automático) |
| **JMeter** | Performance | Teste de carga e tempo de resposta | QA/Dev/Ops |
| **OWASP ZAP** | Segurança | Scanner de vulnerabilidades web | Pipeline (automático) |
| **GitHub Actions** | CI/CD | Orquestração da pipeline (build → test → deploy) | DevOps |
| **GitHub Projects** | Gestão | Kanban + burndown + rastreabilidade | PO, SM, Dev |

### 2.3 Justificativa

**Testes Unitários (JUnit, Jest, pytest):**
- Validam lógica de código isoladamente
- Executam rapidamente (feedback imediato)
- Detectam bugs cedo, reduzindo custos
- Obrigatórios antes de qualquer PR

**Coverage Gutters:**
- Mostra **visualmente** quais linhas estão cobertas por testes
- Desenvolvedor ajusta código/testes em tempo real
- Garante que atingimos mínimo de **40% de cobertura** antes do PR

**SonarQube:**
- Análise estática automatizada (sem rodar código)
- Detecta bugs, vulns, code smells antes de merge
- Bloqueia PR se cobertura < 40% ou críticos encontrados
- Histórico de evolução de qualidade

**Spring Test + H2, React Testing Library, MSW:**
- Testes de integração sem dependências externas (BD em memória, APIs mockadas)
- Isolam testes de falhas de rede/infraestrutura
- Executam rápido (não precisa de ambiente real)

**JMeter + ZAP:**
- JMeter simula múltiplos usuários reais (carga)
- ZAP automatiza busca por vulnerabilidades
- Executados antes de deploy em produção
- Garantem performance e segurança mínimas

**GitHub Actions:**
- Automação total: ao fazer push, tudo roda sem intervenção manual
- Merge automático se tudo passar (reduz bottleneck de aprovação)
- Rastreamento completo de cada etapa

**GitHub Projects:**
- Kanban visual (To Do → In Progress → Done)
- Burndown automático mostra progresso da sprint
- Links diretos PR ↔ Requisito ↔ Issue (rastreabilidade fim-a-fim)

### 2.4 Critérios de Aceite

- ✅ Todas as ferramentas devem estar instaladas e homologadas na máquina do dev
- ✅ SonarQube deve estar rodando e integrado ao GitHub (bloqueia merge automaticamente)
- ✅ Coverage Gutters deve estar ativo no VS Code para feedback visual
- ✅ Testes unitários devem rodar localmente antes de push
- ✅ Pipeline CI/CD deve estar 100% automatizada (nenhuma etapa manual)
- ✅ Critério de bloqueio de merge obrigatório: **cobertura ≥ 40%**
- ✅ Integrations devem estar testadas e documentadas

---

## 3. Implementação

### 3.1 Descrição

A implementação de QA segue um ciclo contínuo dentro do sprint:

**Fase 1: Preparação (Antes do Desenvolvimento)**
1. PO define histórias com **critérios de aceite explícitos** (exemplo: "Dado que faço login com email inválido, quando clico em Entrar, então vejo mensagem de erro")
2. Dev lê critérios e identifica quais testes unitários são necessários
3. Dev configura ambiente local com Coverage Gutters

**Fase 2: Desenvolvimento com Testes (TDD)**
1. Dev escreve teste unitário que **falha** (red)
2. Dev escreve código mínimo pra fazer teste passar (green)
3. Dev refatora código mantendo testes verdes
4. Dev usa Coverage Gutters para visualizar cobertura
5. Quando cobertura ≥ 40% + código funcional → commit local

**Fase 3: PR + Code Review**
1. Dev faz push e abre PR (GitHub)
2. Template de PR já pede: ID do requisito, descrição, testes adicionados
3. Outro dev revisa em 1-2h
4. Revisores checam: código limpo? Testes cobrem casos críticos? Atende critérios de aceite?
5. Se OK → aprova; se não → comentários com sugestões

**Fase 4: Pipeline CI (Automática)**
1. GitHub Actions dispara automaticamente quando PR é aberto ou atualizado
2. Etapas:
   - Build: compila código
   - SonarQube: analisa cobertura, bugs, vulns
   - Testes: rodam todos os testes (JUnit, Jest, pytest)
3. Se **cobertura < 40%** ou bugs críticos → pipeline falha, PR bloqueado
4. Se **tudo OK** → merge automático liberado

**Fase 5: Validação Manual (Staging)**
1. Feature já está em branch de staging automaticamente
2. QA/Dev/PO acessam ambiente de staging
3. Testam manualmente seguindo critérios de aceite
4. Testes exploratórios: fluxo completo, edge cases, UX
5. Se bug encontrado → issue aberta com link ao PR, retorna ao dev

**Fase 6: Performance & Segurança**
1. Dev/QA executa JMeter: simula N usuários simultâneos
2. Verifica tempo de resposta < 2s
3. ZAP scanner: procura por vulnerabilidades web
4. Se falhar → issue aberta, dev invesiga causa raiz

**Fase 7: Aprovação & Deploy**
1. PO valida critérios de aceite em staging
2. Se tudo OK → aprova feature para produção
3. GitHub Actions faz deploy automaticamente
4. Card move para "Done"

**Fase 8: Monitoramento**
1. Logs de produção monitorados continuamente
2. Alertas para erros, timeout, crashes
3. Se bug crítico encontrado → hotfix criado, volta pro fluxo
4. Sprint Review: equipe valida features entregues
5. Sprint Retrospectiva: discute melhorias no processo QA

### 3.2 Validação de Funcionamento

Cada etapa tem critérios de validação claros:

| Etapa | Validação | Critério |
|-------|-----------|----------|
| Requisitos | Critérios de aceite escritos | Histórias têm ≥ 3 critérios explícitos |
| Dev local | Testes rodam, Coverage Gutters ativo | ✅ Cobertura ≥ 40% no local |
| PR | Code review realizado | ✅ ≥ 1 aprovação, template preenchido |
| CI/SonarQube | Pipeline passa | ✅ 0 bugs críticos, 0 vulns críticas, cobertura ≥ 40% |
| CI/Testes | Todos os testes verdes | ✅ 0 testes falhando |
| Manual | QA testa em staging | ✅ Nenhum bug crítico encontrado |
| Performance | JMeter passa | ✅ Tempo resposta < 2s, carga suportada |
| Segurança | ZAP scanner passa | ✅ 0 vulns críticas |
| PO | PO aprova | ✅ Feature atende requisitos |
| Deploy | Feature em produção | ✅ Logs mostram 0 erros |

### 3.3 Rastreabilidade

Todo requisito tem um ID (ex.: `REQ-001`). Esse ID aparece em:

1. **Histórias no GitHub Projects:** REQ-001 no título ou descrição
2. **PR:** Template inclui ID (ex.: "Closes REQ-001")
3. **Testes:** Testes unitários têm comentários com ID (ex.: `// Testa REQ-001 - login com email inválido`)
4. **Issue de bug:** Se bug encontrado, issue menciona qual REQ causou (rastreabilidade reversa)
5. **SonarQube:** Métricas são agregadas por requisito (cobertura total para REQ-001, etc.)

Resultado: **PO consegue ver ao vivo** quais requisitos têm testes, qual a cobertura e se algum bug foi encontrado.

---

## 4. Testes

### 4.1 Descrição

Testes são executados em **múltiplas camadas** e **múltiplos momentos**:

- **Localmente (Dev):** Unitários + cobertura em tempo real
- **No PR (Código Review):** Revisão de qualidade
- **Na Pipeline (CI):** Automatizados + análise estática
- **Em Staging (Manual):** Funcional + exploratório
- **Em Produção (Monitoramento):** Logs + alertas

### 4.2 Tipos de Testes

#### **Testes Unitários (Automatizados, rápidos)**

**Camada Backend (Spring Boot) - JUnit:**
```java
@Test
void testLoginComEmailInvalido() {
    // Arrange
    String email = "email_invalido";
    // Act
    LoginResponse response = loginService.login(email, "senha123");
    // Assert
    assertEquals(LoginResponse.INVALID_EMAIL, response.getStatus());
}
```
- Cada método tem seu teste
- Rodam em < 1ms (feedback imediato)
- Desenvolvedor executa antes de commit

**Camada Frontend (React) - Jest:**
```javascript
test('deve exibir mensagem de erro com email inválido', () => {
    render(<LoginForm />);
    fireEvent.change(screen.getByPlaceholderText('Email'), { target: { value: 'invalido' } });
    fireEvent.click(screen.getByText('Entrar'));
    expect(screen.getByText('Email inválido')).toBeInTheDocument();
});
```
- Testa componentes isoladamente
- Simula interações do usuário (click, input)
- Rápido (não precisa de servidor real)

**Camada ETL (Python) - pytest:**
```python
def test_extract_csv_valido():
    # Arrange
    dados = [{'id': 1, 'nome': 'João'}]
    # Act
    resultado = extract_csv(dados)
    # Assert
    assert resultado['status'] == 'success'
    assert len(resultado['data']) == 1
```
- Testa funções ETL isoladamente
- Mock de dados/APIs quando necessário
- Rápido

**Execução local:**
```bash
# Backend
./mvnw test

# Frontend
npm test

# ETL
pytest --cov=src
```

**Coverage Gutters (IDE):**
- Desenvolvedor visualiza em VS Code quais linhas estão cobertas (verde) e quais não (vermelho)
- Ajusta testes em tempo real até atingir ≥ 40%

#### **Testes de Integração (Automatizados, um pouco mais lentos)**

**Backend - Spring Test + H2:**
```java
@SpringBootTest
@AutoConfigureMockMvc
void testLoginFluxoCompleto() {
    // Arrange: H2 (BD em memória) já tem usuário mock
    // Act
    MockHttpServletResponse response = mockMvc.perform(
        post("/api/login")
        .contentType(APPLICATION_JSON)
        .content("{\"email\": \"user@test.com\", \"password\": \"123\"}"))
        .andReturn()
        .getResponse();
    // Assert
    assertEquals(200, response.getStatus());
}
```
- Testa feature completa (controller → service → DAO)
- BD em memória (H2) evita dependências externas
- Rápido (não precisa de servidor real)

**Frontend - React Testing Library + MSW (Mock Service Worker):**
```javascript
test('deve fazer login e redirecionar para dashboard', async () => {
    // MSW já tá mockando a API
    render(<LoginPage />);
    fireEvent.change(screen.getByPlaceholderText('Email'), { target: { value: 'user@test.com' } });
    fireEvent.change(screen.getByPlaceholderText('Senha'), { target: { value: '123' } });
    fireEvent.click(screen.getByText('Entrar'));
    
    await waitFor(() => {
        expect(window.location.pathname).toBe('/dashboard');
    });
});
```
- Testa fluxo completo no frontend
- APIs são mockadas (MSW) → não precisa de backend real
- Rápido

**Execução na Pipeline CI:**
- Todos os testes rodam automaticamente quando PR é aberto
- SonarQube coleta cobertura total

#### **Testes Manuais / Exploratórios (QA, antes do deploy)**

**Cenário 1: Login válido**
- ✅ Usuário consegue fazer login com credenciais corretas?
- ✅ Redirecionado para dashboard?
- ✅ Sessão persiste (refresh de página)?

**Cenário 2: Login inválido**
- ✅ Mensagem de erro é clara?
- ✅ Campo de senha é limpo após erro?
- ✅ Link "Esqueci a senha" funciona?

**Cenário 3: Casos extremos**
- ✅ E se enviar email com espaços? (`" user@test.com "`)
- ✅ E se clicar 10x no botão Entrar rapidamente? (race condition)
- ✅ E se mudar idioma durante login? (i18n)
- ✅ E se desligar internet no meio do login? (retry/timeout)

**Ferramentas:**
- Navegador: Chrome Dev Tools (rede, console)
- Staging: ambiente com dados reais (mas não produção)
- Checklist: critérios de aceite do PO

#### **Testes de Performance (Dev/QA, antes de deploy)**

**JMeter - Simular carga:**
```
Cenário: 100 usuários fazendo login simultâneos
- Ramp-up: 10s (100 usuários em 10s)
- Duration: 60s
- Think time: 2s

Resultados:
- Tempo médio resposta: 1.2s ✅ (< 2s)
- 95º percentil: 1.8s ✅
- Taxa de erro: 0% ✅
- Throughput: 50 req/s ✅
```

Se falhar:
- Dev investigar: banco de dados lento? Cache não funcionando? Leak de memória?
- Issue aberta, feature retorna ao backlog para otimização

#### **Testes de Segurança (Automático na Pipeline)**

**OWASP ZAP - Scanner de vulnerabilidades:**
```
Varrimento:
- SQL Injection: ✅ sem vulns
- XSS (Cross-Site Scripting): ✅ sem vulns
- CSRF: ✅ token presente
- Sensitive Data Exposure: ✅ HTTPS ativo
- Auth bypass: ✅ validações no backend

Se falhar:
- Pipeline bloqueia
- Dev corrige vulnerabilidade encontrada
```

### 4.3 Critérios de Aceite para Testes

Para **TODA feature** ser aprovada:

1. ✅ **Testes Unitários:** ≥ 40% de cobertura (validado por SonarQube)
2. ✅ **Testes de Integração:** fluxo completo em memoria (H2, MSW)
3. ✅ **Code Review:** ≥ 1 aprovação de colega
4. ✅ **Pipeline CI:** build ✅, testes ✅, SonarQube ✅
5. ✅ **Testes Manuais:** QA valida critérios de aceite do PO em staging
6. ✅ **Performance:** tempo resposta < 2s (JMeter)
7. ✅ **Segurança:** 0 vulns críticas (ZAP)
8. ✅ **PO Approval:** PO valida que feature atende requisitos

**Nenhuma feature chega a produção sem cumprir todos os 8 critérios.**

### 4.4 Rastreamento e Métricas

Cada teste é rastreado:

| Teste | ID Requisito | Status | Cobertura | Data |
|-------|--|--|--|--|
| testLoginComEmailInvalido() | REQ-001 | ✅ PASS | 85% | 2025-11-22 |
| testLoginFluxoCompleto() | REQ-001 | ✅ PASS | 90% | 2025-11-22 |
| testValidacaoXSS() | REQ-001 | ✅ PASS | ZAP ✅ | 2025-11-22 |

**SonarQube Dashboard:**
- Cobertura total: 42% ✅
- Bugs críticos: 0 ✅
- Vulns críticas: 0 ✅
- Code Smells: 3 ↓ (diminuindo)

**GitHub Projects (Rastreabilidade):**
- Card (REQ-001) → PR (com testes) → SonarQube ✅ → Staging ✅ → PO Approval ✅ → Deploy ✅

---

## 5. Resumo: Qualidade em Cada Etapa

| Etapa | O Que Validar | Ferramenta/Responsável | Critério Bloqueador |
|-------|--|--|--|
| **Requisitos** | Critérios de aceite claros | PO + SM | Histórias têm ≥ 3 critérios |
| **Dev Local** | Testes unitários rodam | Dev + Coverage Gutters | Cobertura ≥ 40% |
| **Code Review** | Código limpo, testes OK | Colega Dev | ≥ 1 aprovação |
| **CI/SonarQube** | Cobertura + bugs + vulns | Pipeline automática | Cobertura ≥ 40%, 0 críticos |
| **CI/Testes** | Testes automatizados passam | Pipeline automática | 100% testes verdes |
| **Staging (Manual)** | Critérios de aceite | QA/Dev/PO | 0 bugs críticos |
| **Performance** | Tempo resposta + carga | JMeter | < 2s, carga suportada |
| **Segurança** | Vulns web | ZAP (automático) | 0 críticas |
| **PO Approval** | Feature atende requisito | PO | Aprovação |
| **Produção** | Logs sem erros | Monitoramento | 0 erros críticos 1h após deploy |

---

## 6. Observações Finais

- **Qualidade é responsabilidade compartilhada**, não tarefa do QA sozinho
- **TDD + Coverage Gutters** garantem código testado desde o início
- **Pipeline automatizada** bloqueia merges ruins, evita surpresas
- **40% de cobertura** é mínimo realista; times maduros atingem 70-80%
- **Rastreabilidade fim-a-fim** (requisito → PR → teste → deploy) dá visibilidade ao PO
- **Feedback rápido** (bug detectado hoje, corrigido amanhã) reduz custos
- **Tudo mensurável** (cobertura, tempo resposta, bugs/sprint)
- **Tudo automatizado** (não depende de pessoa esquecer de fazer)

A validação manual e automática trabalham juntas: máquinas garantem padrões técnicos (cobertura, bugs, vulns), humanos garantem que feature faz sentido pro usuário (critérios de aceite, UX).

# Template de Documentação – Processo | Equipe Neo Horizon

## Introdução

Este documento descreve a função **[Nome da Função – ex.: QA, Database, Monitoramento]** dentro da Dimensão de Processo da **Equipe Neo Horizon**.

---

## 1. Dimensão: **Processo**

### 1.1 Fluxo de Trabalho

* **Descrição:**
  Detalhar as etapas que compõem o fluxo de trabalho da função.

---

### 1.2 Tecnologias

* **Descrição:**
  Listar as ferramentas, frameworks e integrações utilizadas na função.

* **Finalidade:**
  Explicar o propósito de cada tecnologia dentro do processo.

* **Justificativa:**
  Descrever por que as tecnologias foram escolhidas e como contribuem para automação, integração, qualidade ou monitoramento.

* **Critérios de aceite:**

  * Ferramentas padronizadas e homologadas pela equipe.
  * Integrações estáveis e documentadas.

---

### 1.3 Implementação

* **Descrição:**
  Descrever como as entregas são disponibilizadas e validadas dentro do ambiente da equipe, garantindo que estejam prontas para uso e alinhadas aos padrões definidos.

* **Critérios de aceite:**

  * Entregas concluídas conforme os requisitos estabelecidos.
  * Validação de funcionamento e conformidade realizada.
  * Disponibilização documentada e rastreável.

---

### 1.4 Testes

* **Descrição:**
  Explicar os tipos de testes aplicados (unitários, integração, regressão, performance, etc.) e como são executados.

---