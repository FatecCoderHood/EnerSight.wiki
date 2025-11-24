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

### ** Testes de Integração**

Eles validam:

- Comunicação entre ETL → Backend → Frontend;  
- Contratos API e padronização de dados;  
- Fluxos completos de extração, processamento e exibição;  
- Tratamento de exceções, falhas de rede e dados inválidos.  
- Mínimo aceitável: **80%** das classes e métodos críticos.