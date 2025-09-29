# Continuous Integration (CI)

---

## 1. Introdução

Este documento descreve a função Continuous Integration dentro do ambiente DevOps da Equipe Neo Horizon.

O objetivo é detalhar práticas, atividades e ferramentas utilizadas, assegurando um ambiente de fluxo estável de commits para produção.

No contexto do DevOps, a Integração Contínua permite um fluxo de trabalho contínuo desde a montagem do ambiente de desenvolvimento até o deploy da aplicação para o ambiente produtivo.

<a id="secao1"></a>

### Definição de Conceitos e Benefícios do CI

Continuous Integration (CI), ou Integração Contínua em português, é uma prática de desenvolvimento de software onde cada membro da equipe é capaz de facilmente subir alterações no código diariamente para o ambiente de produção.

A prática de Continuous Integration permite os seguintes benefícios, sendo de extrema importância para o projeto:
- Redução do risco de atraso de entregas
- Redução do esforço necessário para integrar as atualizações de cada membro
- Facilitar a manutenção do código
- Facilitar o desenvolvimento de novas features.

---

<a id="secao2"></a>

## 2. Exemplos de Boas Práticas de CI

### 2.1 Construção de Pipelines

#### Automatização de Build

O desenvolvedor não deve precisar digitar comandos específicos ou realizar operações pontuais e repetitivas

Requisitos:

- Ter instruções de build salvas dentro do repositório
- Build automatizado deve conter as seguintes 'tasks':
  - Compilação do código
  - Execução de testes (depende da task de compilação)

#### Testes Unitários

Pré-requisito essencial de Integração Contínua. A criação de Testes Unitários garante um maior grau de confiabilidade ao realizar alterações no código do projeto. Exemplos incluem Junit e Xunit.

#### Deploy Automatizado