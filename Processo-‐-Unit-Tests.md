# Processo ‐ Unit Tests

> **Dimensão:** Processo · **Equipe:** CoderHood  
> **Público:** Quem desenvolve no back-end (`6_back`) ou no front-end (`6_front`)  
> **Última verificação contra o código:** 13/11/2026 (conferido em `develop`)  
> **Responsável pela página:** [rtrevizoli@yahoo.com.br](mailto:rtrevizoli@yahoo.com.br)

## 1. Objetivo e escopo

Este documento define **como a equipe escreve, executa e revisa testes unitários** e **como aplicamos TDD** (Test-Driven Development). Use-o em três momentos: **antes** de começar a tarefa, **durante** a implementação e **depois**, antes de abrir ou aprovar o PR.

**Dentro do escopo:** testes unitários (e a camada web isolada do back-end) em `backend/enersight-api` e `frontend`.
**Fora do escopo:** testes E2E, testes de carga e testes dos módulos Python (ver [seção 3](#3-ferramentas-por-módulo)).

### Definições

| Termo | Significado neste projeto |
|---|---|
| **Teste unitário** | Verifica uma parte pequena (classe, método, função) de forma isolada, rápida e determinística. Dependências externas são substituídas por mocks. |
| **Teste de camada web** | Teste unitário de um controller com `MockMvc` _standalone_ (sem Spring Security, sem banco). |
| **Teste de integração** | Verifica várias partes conectadas, por exemplo API + Flyway + PostgreSQL real em container. |
| **TDD** | Ciclo **Red → Green → Refactor**: escrever um teste que falha, fazer o mínimo para passar, melhorar o código com os testes verdes. |

---

## 2. Visão rápida

```
ANTES        Entender o requisito → listar os casos de teste → criar branch
DURANTE      Red → Green → Refactor → (repete, um commit por iteração)
DEPOIS       Suíte completa verde → cobertura → PR → pipeline → revisão
```

Regras que valem sempre:

1. **Teste primeiro** para comportamento novo ou alterado. Para bug: primeiro um teste que reproduz o bug (vermelho), depois a correção.
2. **Um comportamento por teste.**
3. **Nunca apague ou enfraqueça um teste só para ficar verde.** Corrija o código ou ajuste a expectativa de forma deliberada e explique no commit.
4. **O teste precisa falhar pelo motivo certo** antes de você implementar (ver [seção 5.2](#52-red--escreva-um-teste-que-falha)).
5. **Não finja resultado.** Se algo não pôde ser executado (ex.: sem Docker), diga isso no PR.

---

## 3. Ferramentas por módulo

> Esta tabela descreve o que **existe hoje** nos repositórios. Se você adicionar uma ferramenta, atualize esta página no mesmo PR.

| Módulo | Linguagem | Executor | Bibliotecas de apoio | Cobertura | Status |
|---|---|---|---|---|---|
| `backend/enersight-api` | Java 17, Spring Boot | **JUnit 5** | **Mockito** (`MockitoExtension`), **AssertJ**, **Spring MockMvc**, **Testcontainers** (PostgreSQL/PostGIS) | **JaCoCo** → SonarCloud | Em uso |
| `frontend` | Vue 3 + TypeScript + Vite | **Vitest** (ambiente `jsdom`) | `vi.mock`, `vi.fn` do próprio Vitest | **@vitest/coverage-v8** (lcov) → SonarCloud | Em uso |
| `backend/enersight-worker`, `backend/enersight-temporal-series` | Python |, |, |, | **Sem testes e sem executor definido.** Não assuma `pytest`: decida o executor com a equipe antes de adicionar. |

### 3.1 Back-end

- Testes ficam em `backend/enersight-api/src/test/java/com/enersight/`, espelhando o pacote do código de produção.
- Tipos de teste existentes:

| Tipo | Como é escrito | Exemplo no repositório |
|---|---|---|
| Serviço | `@ExtendWith(MockitoExtension.class)`, repositórios e `PasswordEncoder` com `@Mock` | `service/UserServiceTest`, `service/AuthServiceTest` |
| Camada web | `MockMvcBuilders.standaloneSetup(controller)` + `GlobalExceptionHandler` | `controller/ChangePasswordWebLayerTest` |
| Filtro de segurança | teste direto da classe | `security/JwtAuthenticationFilterTest` |
| Integração | `@SpringBootTest` + `@Testcontainers` (PostgreSQL real) | `AuthFlowIntegrationTest` |

- **Lombok e cobertura:** o arquivo `enersight-api/lombok.config` marca o código gerado como `@Generated`, para que ele não conte na cobertura. Não remova.
- **Testes de integração exigem Docker em execução** (o CI usa o Docker do `ubuntu-latest`).

### 3.2 Front-end

- Testes ficam **ao lado do código**, com o sufixo `.test.ts` (padrão `src/**/*.test.ts`, definido em `vite.config.ts`). Exemplos: `src/api/client.test.ts`, `src/service/auth.usecase.test.ts`.
- Hoje cobrem a camada de API e de serviços. **Não há testes de componentes Vue** (`@vue/test-utils` não está instalado); incluí-lo é uma decisão de dependência, combine com a equipe antes.
- Cobertura exclui `*.test.ts` e os mocks (`src/api/mocks/**`, `*Mock*.ts`, `mockData.ts`).

### 3.3 Ferramentas auxiliares

- **Coverage Gutters** (extensão do VS Code, `ryanluker.vscode-coverage-gutters`): mostra no editor as linhas cobertas e não cobertas.
  - Back-end: aponte para `backend/enersight-api/target/site/jacoco/jacoco.xml` (gerado por `mvn verify`).
  - Front-end: aponte para `frontend/coverage/lcov.info` (gerado por `npm run test:coverage`).
- **SonarCloud:** recebe a cobertura do CI e aplica o _quality gate_ ao **código novo** (ver [seção 7](#7-pipeline-e-quality-gate)).

---

## 4. Como executar

Execute **somente os comandos do módulo em que está trabalhando**.

### Back-end (`backend/enersight-api`)

| Objetivo | Comando |
|---|---|
| Rodar todos os testes | `./mvnw test` |
| Rodar uma classe | `./mvnw test -Dtest=UserServiceTest` |
| Rodar um método | `./mvnw test -Dtest=UserServiceTest#nomeDoMetodo` |
| Testes + relatório de cobertura (igual ao CI) | `./mvnw verify` → relatório em `target/site/jacoco/index.html` |

> O CI executa `mvn -B verify`. Se `./mvnw` não estiver disponível no seu ambiente, use `mvn`.
> Se o Docker não estiver ativo, o teste de integração (`AuthFlowIntegrationTest`) não consegue subir o container. Não conclua que o código está quebrado: inicie o Docker ou informe no PR que ele não foi executado.

### Front-end (`frontend`)

Requer Node 24 (é a versão usada no CI).

| Objetivo | Comando |
|---|---|
| Rodar todos os testes | `npm test` |
| Rodar um arquivo | `npx vitest run src/service/auth.usecase.test.ts` |
| Modo observação (útil no TDD) | `npx vitest` |
| Testes + cobertura (igual ao CI) | `npm run test:coverage` |
| Lint | `npm run lint` |

---

## 5. TDD passo a passo

### 5.1 Antes de começar (preparação)

Marque cada item antes de escrever código:

- [ ] Li a tarefa e os critérios de aceite; as regras de negócio estão claras (consulte o `README.md` da raiz para RF/RNF).
- [ ] A branch foi criada a partir de um `develop` atualizado: `<TASK-ID>/<descricao-em-minusculas>` (ex.: `ES-68/change-own-password`).
- [ ] A suíte atual está **verde** antes de eu mexer (`./mvnw test` ou `npm test`). Assim, qualquer falha futura é minha.
- [ ] Escrevi uma **lista de casos de teste** (veja abaixo).

**Lista de casos de teste.** Antes do primeiro teste, escreva em texto (no PR ou em um rascunho) os comportamentos esperados:

| Categoria | Pergunte-se | Exemplo (ES-68, trocar a própria senha) |
|---|---|---|
| Caminho feliz | Qual é o uso normal? | Senha atual correta → senha nova é gravada com hash |
| Erro | O que pode falhar? | Senha atual incorreta → erro, nada é salvo |
| Regra de negócio | Qual restrição existe? | Senha nova igual à atual → rejeitada |
| Validação de entrada | Vazio, nulo, tamanho, formato? | Senha nova com menos de 8 caracteres → 400 |
| Limites | Menor/maior valor aceito? | Exatamente 8 caracteres → aceita |
| Permissão | Quem pode e quem não pode? | Sem token → 401 (regra do `SecurityConfig`) |

Escolha **um** caso e comece. Vá adicionando casos à lista conforme surgirem.

### 5.2 Red, escreva um teste que falha

1. Escreva **um** teste para o próximo caso da lista, seguindo [Arrange → Act → Assert](#6-convenções-de-código-para-testes).
2. Execute **só esse teste**.
3. Confirme que ele **falha pelo motivo esperado**, isto é, pelo comportamento que ainda não existe.

**Estados "vermelhos" aceitáveis**

| Situação | Aceitável? |
|---|---|
| A asserção falha porque a regra ainda não existe | Sim, é o vermelho ideal |
| Erro de compilação porque a classe/método ainda não existe (ex.: `cannot find symbol`) | Sim, **no primeiro commit de um recurso novo**. É o vermelho natural em linguagens compiladas. |
| Endpoint ainda não existe (404 no teste de camada web) | Sim |
| Falha por mock mal configurado, dado de teste errado ou ambiente quebrado | **Não.** Corrija o teste antes de seguir. |

### 5.3 Green, faça passar com o mínimo

1. Escreva o **código mais simples** que faz o teste passar (consulte a skill `kiss`).
2. Não adicione comportamento que nenhum teste exige.
3. Execute o teste e depois a **suíte do módulo**. Nada pode ter quebrado.

### 5.4 Refactor, melhore com tudo verde

1. Com todos os testes verdes, limpe o código novo e o que você tocou: remova duplicação, melhore nomes, extraia constantes (consulte a skill `clean-code`).
2. Execute a suíte de novo. **Nenhum teste deve mudar de resultado.**
3. **Não pule esta etapa.** Negligenciar o refactor é o erro mais comum em TDD.

> Exemplo real (ES-68, commit 6): a constante `8` estava duplicada em dois DTOs; foi extraída para `PasswordPolicy.MIN_LENGTH` sem alterar comportamento.

### 5.5 Repita

Volte à lista, escolha o próximo caso e repita Red → Green → Refactor. Ao esgotar a lista, siga para a [seção 5.7](#57-depois-de-implementar-fechamento).

### 5.6 Commits em TDD

**Um commit por iteração**, para que o histórico do PR mostre o ciclo. Formato do projeto:

```
<TASK-ID>: <tipo>(<escopo>) <descrição curta em minúsculas>
```

| Etapa | Tipo | Exemplo |
|---|---|---|
| Teste novo ou ajuste de teste | `test` | `ES-68: test(UserManagement) add failing tests for change own password` |
| Implementação | `feat` / `fix` | `ES-68: feat(UserManagement) implement change password with current password check` |
| Refatoração (sem mudar comportamento) | `refactor` | `ES-68: refactor(UserManagement) share the minimum password length between dtos` |

Boas práticas:

- Commits pequenos e frequentes; uma tarefa por commit.
- Se o commit deixa a suíte **vermelha de propósito** (etapa Red), diga isso no corpo do commit ou no PR.
- Em um PR de demonstração de TDD, empurre o próximo commit **somente depois de ler o resultado do pipeline** do anterior (vermelho ou verde).
- Tipos aceitos: `feat`, `fix`, `chore`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `revert`, `hotfix`.

#### Exemplo completo: ES-68, PR #35 em `6_back`

| # | Commit | Pipeline | O que mostra |
|---|---|---|---|
| 1 | `test(UserManagement)` add failing tests for change own password | vermelho | Testes escritos antes do código; erro de compilação |
| 2 | `feat(UserManagement)` implement change password with current password check | vermelho | Implementação parcial; um teste ainda falha |
| 3 | `feat(UserManagement)` reject a new password equal to the current one | verde | Último teste do serviço passa |
| 4 | `test(UserManagement)` add web-layer tests for the change password endpoint | vermelho | Quatro testes falhando com 404 |
| 5 | `feat(UserManagement)` expose change own password endpoint with validation | verde | Endpoint, validação e mapeamento de erro |
| 6 | `refactor(UserManagement)` share the minimum password length between dtos | verde | Refatoração sem mudar comportamento |

### 5.7 Depois de implementar (fechamento)

- [ ] **Suíte completa** do módulo executada e verde.
- [ ] **Cobertura** gerada (`./mvnw verify` ou `npm run test:coverage`) e as linhas novas estão cobertas (verifique com Coverage Gutters).
- [ ] Cada teste novo foi **visto falhando** antes de passar (ou o PR explica por que não foi possível).
- [ ] Nenhum teste foi apagado, desabilitado ou enfraquecido sem justificativa.
- [ ] Casos **permitido e negado** cobertos para código de segurança (JWT, perfis, aprovação de usuário).
- [ ] Mudança de banco: nova migration Flyway validada subindo a aplicação em banco limpo; **nunca edite uma migration já aplicada**.
- [ ] PR aberto para `develop` com: o que foi testado, o comando executado e o resultado. Se algo não foi executado (ex.: integração sem Docker), **diga explicitamente**.
- [ ] Pipeline do PR verde (testes, cobertura e Sonar). Se ficou vermelho, leia o motivo antes de corrigir.

**Bug encontrado depois (em integração, homologação ou produção):** escreva primeiro um teste unitário que o reproduz e só então corrija. Assim ele não volta.

---

## 6. Convenções de código para testes

### 6.1 Princípios

| Princípio | Na prática |
|---|---|
| **Rápido** | Sem rede real, sem banco real, sem `sleep`. Só testes de integração usam infraestrutura. |
| **Determinístico** | Nada de data/hora ou aleatoriedade sem controle; não dependa de dados locais do desenvolvedor. |
| **Independente** | Um teste não depende da ordem nem do resultado de outro. Limpe estado global (ex.: `SecurityContextHolder`, `localStorage`). |
| **Legível** | Quem lê o nome entende o comportamento sem abrir o corpo. |
| **Um comportamento por teste** | Várias asserções são aceitáveis se verificam o mesmo comportamento. |

### 6.2 Estrutura: Arrange → Act → Assert

Separe as três fases com linha em branco. Sem comentários desnecessários.

```java
@Test
void changePasswordRejectsAWrongCurrentPassword() {
    // Arrange
    when(userRepository.findById(id)).thenReturn(Optional.of(user));
    when(passwordEncoder.matches("wrong", user.getPasswordHash())).thenReturn(false);

    // Act + Assert
    assertThatThrownBy(() -> userService.changePassword(principal, request("wrong", "new-password-1")))
            .isInstanceOf(InvalidPasswordChangeException.class);
    verify(userRepository, never()).save(any());
}
```

> O trecho acima é ilustrativo da estrutura; consulte `UserServiceTest` para o código real.

### 6.3 Nomes

| Local | Regra | Exemplo |
|---|---|---|
| Back-end, classe | `<ClasseTestada>Test`; camada web: `<Recurso>WebLayerTest`; integração: `<Fluxo>IntegrationTest` | `UserServiceTest`, `ChangePasswordWebLayerTest` |
| Back-end, método | `camelCase` descrevendo o **comportamento e o resultado**, sem prefixo `test` | `validRequestReturns204AndChangesThePasswordOfTheAuthenticatedUser` |
| Front-end, arquivo | `<arquivo>.test.ts` ao lado do código | `client.test.ts` |
| Front-end, caso | `describe('<unidade>')` + `it('<comportamento em frase>')` | `it('maps the API user to the UI shape on login')` |

Nomes de testes e identificadores ficam **em inglês**, como o restante do código.

### 6.4 Mocks e dados de teste

- **Mocke apenas as fronteiras** (repositórios, encoder, clientes HTTP, `localStorage`). Não mocke a classe que está sendo testada.
- **Mockito em modo estrito** (`MockitoExtension`): stubs que não são usados fazem o teste falhar. Não crie stubs "por precaução". Se a regra é verificada _antes_ de consultar o repositório, o teste não deve configurar o repositório.
- Prefira **dados pequenos e inline**. Não use os CSVs grandes do repositório em testes.
- Use `verify(..., never())` para provar que algo **não** aconteceu (ex.: `save` não é chamado em caso de erro).
- No front-end, `vi.mock(...)` deve vir **antes** do `import` do módulo testado.

### 6.5 O que sempre cobrir

- Entrada vazia ou ausente, elemento único, caso típico, valores-limite, duplicados.
- Caminhos de erro: validação, não encontrado, não autorizado.
- Código de segurança: **permitido e negado**.

### 6.6 O que evitar

- Testes que apenas repetem a implementação, ou que verificam constantes, getters triviais ou comportamento do framework.
- Copiar os mesmos casos em várias classes de teste.
- Asserções vagas (`assertNotNull` como única verificação).
- Teste que passa mesmo se o código for removido.
- Perseguir percentual de cobertura sem verificar comportamento.

### 6.7 Camada web e segurança: duas armadilhas conhecidas

1. Os testes de camada web usam `MockMvc` **standalone**, **sem a cadeia do Spring Security**. Eles **não** conseguem provar a regra "sem token → 401". Essa regra vem do `SecurityConfig` (`anyRequest().authenticated()`); para testá-la é preciso um teste com a cadeia de segurança (ex.: `@SpringBootTest` + `MockMvc`, como em `AuthFlowIntegrationTest`).
2. O cliente HTTP do front-end encerra a sessão e redireciona para `/login` em **qualquer 401** fora do login. Por isso, um erro de regra de negócio do usuário logado (ex.: senha atual errada) deve retornar **400**, não 401.

---

## 7. Pipeline e quality gate

Os repositórios têm um workflow `CI` que roda em PR para `develop`/`release` e em push para `develop`.

| Repositório | Job | Passos relacionados a testes |
|---|---|---|
| `6_back` | `enersight-api (test, coverage, sonar)` | `mvn -B verify` (todos os testes + JaCoCo) → análise SonarCloud. Em falha, publica `target/surefire-reports` como artefato. |
| `6_front` | `frontend (lint, build, sonar)` | `npm run lint` → `npm run test:coverage` → type-check (`vue-tsc`, **não bloqueante** hoje) → builds → análise SonarCloud |

- O **quality gate** do SonarCloud avalia o **código novo** (cobertura, duplicação, bugs, vulnerabilidades, hotspots). Consulte o projeto no SonarCloud para os limites vigentes.
- O passo do Sonar não espera o resultado do gate, a menos que `-Dsonar.qualitygate.wait=true` seja adicionado. Veja o status no PR.
- Se o PR ficar vermelho, abra os detalhes do check. No back-end, baixe o artefato `surefire-reports` quando houver.

Mais detalhes em `docs/ci-pipeline.md` no repositório raiz.

---

## 8. Solução de problemas

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| `AuthFlowIntegrationTest` falha ao iniciar, com erro de container | Docker não está em execução | Inicie o Docker e rode de novo |
| `UnnecessaryStubbingException` | Stub do Mockito não utilizado (modo estrito) | Remova o stub ou corrija a ordem da regra no código |
| Teste de camada web retorna 404 | Endpoint ainda não existe (esperado na etapa Red) ou rota digitada errada | Confira o caminho e o `@RequestMapping` |
| `npm test` ou `vite` falham com erro de versão | Node antigo | Use Node 24 |
| Cobertura baixa por classes com Lombok | `lombok.config` ausente ou alterado | Restaure `lombok.addLombokGeneratedAnnotation = true` |
| Teste passa local e falha no CI | Dependência de ordem, de dado local, de relógio ou de Docker | Torne o teste independente e determinístico |

---

## 9. Checklist rápido para colar no PR

```markdown
### Testes
- [ ] Lista de casos de teste escrita antes de implementar
- [ ] Cada teste novo foi visto falhando pelo motivo esperado antes de passar
- [ ] Refatoração feita com a suíte verde
- [ ] Suíte completa do módulo executada: `<comando>` → <resultado>
- [ ] Cobertura gerada e linhas novas cobertas
- [ ] Casos permitido/negado cobertos (se envolve segurança)
- [ ] Nada executado que eu não tenha dito (ex.: integração sem Docker)
```

---

## 10. Pendências e decisões em aberto

- **Python (`enersight-worker`, `enersight-temporal-series`):** sem testes. A equipe precisa **escolher o executor** (por exemplo `pytest`) antes de adotar. Mantenha dependências de teste fora do `requirements.txt` de produção.
- **Testes de componentes Vue:** exigem uma dependência nova (ex.: `@vue/test-utils`). Decisão pendente.
- **Type-check do front-end (`vue-tsc`)** roda como não bloqueante no CI por erros antigos.
- **Quality gate** não bloqueia o passo do Sonar por padrão.

## 11. Referências

- Martin Fowler: [UnitTest](https://martinfowler.com/bliki/UnitTest.html), [TestPyramid](https://martinfowler.com/bliki/TestPyramid.html), [TestDrivenDevelopment](https://martinfowler.com/bliki/TestDrivenDevelopment.html)
- Kent Beck, _Test-Driven Development: By Example_
- [JUnit 5](https://junit.org/junit5/docs/current/user-guide/) · [Mockito](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html) · [AssertJ](https://assertj.github.io/doc/) · [Testcontainers](https://java.testcontainers.org/)
- [Vitest](https://vitest.dev/guide/) · [Vitest Coverage](https://vitest.dev/guide/coverage)
- Repositório: `docs/ci-pipeline.md`, `.github/skills/testing/SKILL.md`, `.github/skills/kiss/SKILL.md`, `.github/skills/clean-code/SKILL.md`
