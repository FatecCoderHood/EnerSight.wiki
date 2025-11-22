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

## 2 Construção de Pipelines

- 1 Pipeline que compila e executa os testes. Ativado em cada push.
  * Assim se o código commitado apresentar erro em algum teste, o dev já ficará ciente do erro e já poderá arrumá-lo imediatamente
- 1 Pipeline ativado em cada PR para a main ou branches intermediárias que também realizar o deploy da aplicação. Se não houver erros na execução do deploy, a PR é aprovada e mergeada automaticamente
  * Além de já garantir que não haja erros de testes com a pipeline anterior. Já garante-se que não seja commitado nada para a main que apresente algum erro de build ou na hora de subir a aplicação para produção
- 1 Pipeline de integração com o SonarQube
  * Pipeline exclusiva para atender o requisito da matéria de Laboratório de Banco de Dados V

Logo, serão 3 pipelines por repositório (Back, Front, ETL). Totalizando 9 pipelines para o projeto

### 2.2 Estratégias adotadas com a implementação do processo de CI

- Deve-se apenas commitar testes que já estejam rodando. Em casos de testes de integração de features ainda não finalizadas, deve-se usar as branches intermediárias. Evitando que a main possua código não testado.

