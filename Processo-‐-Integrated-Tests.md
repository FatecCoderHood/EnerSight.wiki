# Integrated Tests – Processo | Equipe Neo Horizon

## Introdução

Este documento descreve a função dos **Testes de Integração (Integrated Tests)** dentro do Processo da Equipe Neo Horizon.

Tais testes garantem que todas as partes do sistema — Frontend, Backend e ETL — funcionem corretamente quando integradas, seguindo regras de negócio, padrões técnicos e políticas de qualidade.

---

O fluxo de trabalho da função segue etapas estruturadas:

1. **Designação do responsável técnico:**  
   Um único desenvolvedor atua como mantenedor central dos testes de integração.

2. **Criação e padronização dos testes:**  
   Testes são criados com foco em regras de negócio, comunicação entre módulos e fluxos reais.  
   Arquivos seguem convenção `Integration_...`.

3. **Revisão e validação pelo QA:**  
   Antes de qualquer merge, o QA avalia cobertura, precisão e conformidade.

4. **Execução automática no CI/CD:**  
   Todo commit ou pull request dispara automaticamente a execução dos testes via GitHub Actions.

---

## 1.2 Tecnologias

### Descrição

As tecnologias usadas cobrem as três camadas do projeto:

| Camada | Linguagem | Framework de Teste | Ferramentas Complementares |
|--------|------------|--------------------|----------------------------|
| ETL | Python | pytest | unittest.mock, pytest-httpserver, coverage.py |
| Backend | Java (Spring Boot) | JUnit 5 | Mockito, Testcontainers, Jacoco |
| Frontend | JavaScript/TypeScript | Jest + React Testing Library | Mock Service Worker (MSW) |

---

### Finalidade

- Permitir simulação realista da comunicação entre os módulos do sistema.  
- Garantir estabilidade, rastreabilidade e automação nos testes.  
- Facilitar validação de regras de negócio, fluxos ponta a ponta e comportamento do sistema.

---

### Justificativa

- Frameworks amplamente utilizados e integráveis ao pipeline DevOps;  
- Suporte a mocks avançados, testes isolados e integração real;  
- Compatibilidade direta com Jacoco, Coverage.py, MSW e GitHub Actions;  
- Padronização entre todas as camadas do projeto.

---

### Critérios de Aceite

- Uso exclusivo de ferramentas homologadas;  
- Documentação clara e completa das integrações;  
- Execução estável em ambientes de teste isolados;  
- Compatibilidade com CI/CD e com práticas de qualidade.

---

## 1.3 Implementação

### Descrição

As entregas da função são disponibilizadas por meio de arquivos de teste padronizados, com validação em ambiente isolado.  
Cada teste:

- Simula fluxos reais de ponta a ponta;  
- Verifica regras de negócio;  
- É documentado, passível de auditoria e rastreável.

### Critérios de Aceite

- Testes entregues conforme requisitos funcionais e técnicos;  
- Passagem sem erros no pipeline;  
- Documentação adequada;  
- Cobertura mínima de métodos críticos atingida.

---

## 1.4 Testes

### **Testes de Integração**

Eles validam:

- Comunicação entre ETL → Backend → Frontend;  
- Contratos API e padronização de dados;  
- Fluxos completos de extração, processamento e exibição;  
- Tratamento de exceções, falhas de rede e dados inválidos.  
- Mínimo aceitável: **80%** das classes e métodos críticos.

Exemplo:

Abaixo temos um **exemplo prático** de teste de integração para o **ETL**:

Tem ele como objetivos, validar:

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