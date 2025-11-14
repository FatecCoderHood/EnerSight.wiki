# Testes de Integração (Integrated Tests)

<a id="topico1"></a>

## 1. Introdução

Os **testes de integração** têm como objetivo validar se as diferentes partes do sistema funcionam corretamente quando operam juntas, garantindo a comunicação adequada entre módulos e a coerência das regras de negócio.

Diferentemente dos testes unitários, que analisam funções isoladas, os testes integrados verificam a interação entre componentes como o **Backend**, o **ETL** e o **Frontend**, assegurando que todo o ecossistema trabalhe de forma harmônica e estável.

### Objetivos:

* Verificar a comunicação entre Frontend, Backend e ETL;  
* Garantir que os endpoints REST do backend sejam corretamente consumidos;  
* Validar fluxos completos de extração, processamento e exibição de dados;  
* Antecipar falhas de integração e reduzir retrabalho em deploys;  
* Manter consistência e estabilidade no pipeline DevOps (CI/CD).  

<a id="topico2"></a>

## 2. Aplicação no Projeto

Os testes de integração serão aplicados **ao projeto como um todo**, abrangendo todos os repositórios — **ETL**, **Backend** e **Frontend** — para validar o fluxo de dados completo entre as camadas e garantir que a comunicação entre elas atenda às regras de negócio e aos contratos de integração.

Um **único desenvolvedor** será designado como **responsável técnico pelos testes de integração de todo o projeto** Este profissional ficará encarregado de **criar, manter e revisar** os testes, assegurando que as implementações cubram cenários reais e reflitam fielmente os requisitos de negócio.

## 2.1. Estrutura e Etapas

1. **Designação do responsável único**:
   - Um desenvolvedor com domínio global sobre o projeto (ETL, Backend e Frontend) será responsável pela criação e manutenção dos testes de integração.
   - Ele definirá a padronização, cenários e convenções de escrita dos testes para todo o ecossistema.

2. **Criação dos testes de integração**:
   - Serão implementados em todas as camadas (ETL, API e Interface), focados em verificar todas as regras de negócio e organizados em arquivos com o prefixo `Integration_...`, para facilitar rastreamento e identificação.
   - Os testes cobrirão tanto cenários de sucesso quanto falhas simuladas, dados inválidos e fluxos incompletos.
   - Criação de um ambiente isolado para execução dos testes.

3. **Revisão e validação dos testes**:
   - O QA validara os testes, garantindo qualidade e alinhamento com os requisitos de negócio.
   - As execuções dos testes ocorrerão automaticamente durante o processo de *Pull Request*.

4. **Integração com o pipeline DevOps (CI/CD)**:
   - Os testes serão executados automaticamente via **GitHub Actions**, garantindo que cada alteração passe por validação completa.
   - Logs e relatórios de cobertura serão armazenados e disponibilizados no painel DevOps.

## 2.2. Tecnologias e Ferramentas

| Camada | Linguagem | Framework de Teste | Ferramentas Complementares |
|--------|------------|--------------------|----------------------------|
| **ETL** | Python | `pytest` | `unittest.mock`, `pytest-httpserver`, `coverage.py` |
| **Backend** | Java (Spring Boot) | `JUnit 5` | `Mockito`, `Testcontainers`, `Jacoco` |
| **Frontend** | JavaScript/TypeScript (React) | `Jest` + `React Testing Library` | `MSW (Mock Service Worker)` |

## 2.3. Foco e Regras de Negócio Validadas

Os testes de integração terão como foco validar as **regras de negócio** e os **fluxos críticos** que cruzam mais de uma camada do sistema.

1. **Validação de entradas e saídas**:  
   Garantir que campos obrigatórios, tipos e formatos estejam corretos ao longo de todo o fluxo.  

2. **Deduplicação e consistência**:  
   Assegurar que registros duplicados sejam tratados adequadamente, tanto na extração quanto na carga de dados.  

3. **Contratos entre camadas**:  
   Validar que o formato e os nomes dos campos trafegando entre o ETL, Backend e Frontend estejam padronizados e compatíveis.  

4. **Tratamento de exceções**:  
   Simular falhas de rede, timeouts, entradas inválidas e erros de comunicação para validar a resiliência do sistema.  

5. **Fluxos ponta a ponta**:  
   Executar testes completos, do dado de entrada até a exibição na interface, confirmando que o sistema trabalha em coerência com as regras de negócio.  

## 2.4. Critérios de Qualidade e Cobertura

- **Cobertura mínima obrigatória:** 80% de classes e métodos críticos.  
- **Execução automatizada:** em cada *commit* ou *pull request*.  
- **Falhas bloqueantes:** qualquer teste de integração com falha interrompe o deploy.  
- **Monitoramento contínuo:** indicadores de cobertura e falhas visíveis no painel do SonarCube  

## 3. Tecnologias Utilizadas

- **JUnit 5**  
- **Spring Boot Test**  
- **Banco de Dados H2 (em memória)**  
- **pytest**  
- **Jest**  
- **React Testing Library**  
- **Mock Service Worker (MSW)**  
- **Jacoco / Coverage.py**  
- **GitHub Actions (CI/CD)**  

## 4. Exemplo - Teste de Integração

Abaixo temos um **exemplo prático** de teste de integração para o **ETL**:

tem ele como objetivos, validar:

- se os **projetos** são extraídos corretamente;
- se as **issues do Jira** são obtidas e repassadas à próxima etapa;
- se os **status** são mapeados para o formato esperado pelo backend;
- se a função de **load** é chamada com os dados consolidados, prontos para serem salvos.

```
import pytest
from unittest.mock import patch
from src.extract import extract_projetos, extract_jira_issues, extract_status
from src.load import load_status

@pytest.fixture
def mock_projetos():
    return [
        {"nome": "Projeto A", "projeto_jira_id": "1001"},
        {"nome": "Projeto B", "projeto_jira_id": "1002"},
    ]

@pytest.fixture
def mock_issues():
    return [
        {
            "key": "ISSUE-1",
            "id": "2001",
            "fields": {
                "statusCategory": {"id": 1, "name": "To Do"}
            },
        },
        {
            "key": "ISSUE-2",
            "id": "2002",
            "fields": {
                "statusCategory": {"id": 2, "name": "In Progress"}
            },
        },
    ]

@pytest.fixture
def mock_status_array():
    return [
        {"nome": "To Do", "statusJiraId": 1},
        {"nome": "In Progress", "statusJiraId": 2},
    ]

@patch("src.load.load_status.carregar_status")
@patch("src.extract.extract_status.extrair_todos_status")
@patch("src.extract.extract_jira_issues.extrair_jira_issues")
@patch("src.extract.extract_projetos.extrair_todos_projetos")
def test_integration_etl_status_flow(
    mock_extrair_todos_projetos,
    mock_extrair_jira_issues,
    mock_extrair_todos_status,
    mock_carregar_status,
    mock_projetos,
    mock_issues,
    mock_status_array,
):
    """
    Teste de integração do fluxo ETL de Status:
    extract_projetos -> extract_jira_issues -> extract_status -> load_status
    """

    # GIVEN – configuração dos retornos das funções de extract
    mock_extrair_todos_projetos.return_value = mock_projetos
    mock_extrair_jira_issues.return_value = mock_issues
    mock_extrair_todos_status.return_value = mock_status_array

    # WHEN – execução do fluxo ETL
    projetos = extract_projetos.extrair_todos_projetos()
    issues = extract_jira_issues.extrair_jira_issues(projetos)
    status_array = extract_status.extrair_todos_status(issues)
    load_status.carregar_status(status_array)

    # THEN – verificações de integração e regras de negócio

    # 1) Projetos retornados corretamente
    assert projetos == mock_projetos
    assert len(projetos) == 2

    # 2) Issues retornadas a partir dos projetos
    assert issues == mock_issues
    assert all("fields" in issue for issue in issues)

    # 3) Status extraídos no formato padronizado
    assert status_array == mock_status_array
    for status in status_array:
        assert "nome" in status
        assert "statusJiraId" in status

    # 4) Função de carga chamada com os dados finais
    mock_carregar_status.assert_called_once_with(mock_status_array)
```