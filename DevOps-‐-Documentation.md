# Padrão de Documentação – Equipe Neo Horizon

## Introdução

Este documento define o **padrão de documentação** utilizado pela **Equipe Neo Horizon** no **GitHub Wiki**, com o objetivo de garantir **consistência**, **clareza** e **facilidade de manutenção**.

A documentação do projeto será feita no **GitHub Wiki**, descrevendo todo o processo de desenvolvimento usando o **Scrum**, dividida em **páginas**, cada uma focada em um tópico específico, conforme descrito nas próximas seções.

A documentação abrange todo o ciclo do projeto: **o que será feito, como será feito, quais tecnologias e processos serão utilizados**.

* **[1ª Seção – DevOps](#secao1)**
* **[2ª Seção – Desenvolvimento](#secao2)**
* **[3ª Seção – Conclusão](#secao3)**

---

## Estrutura Geral

<a id="secao1"></a>

### 1ª Seção: **DevOps**

**Foco:** Processos, ferramentas e decisões técnicas.

Esta seção é dedicada à documentação da **implementação de práticas DevOps** pela equipe.
Cada membro da equipe Neo Horizon tem responsabilidades específicas em DevOps e apresentará, em páginas próprias, **como implementou sua parte do processo**.

#### Divisão da seção:

1. **Visão Geral**

   * **Objetivo:** Explicar o conceito de DevOps e a importância de práticas como CI/CD, IaC e testes automatizados.
   * **Relevância para o projeto:** Descrever o impacto da prática no contexto do projeto, citando **prós, contras, dificuldades e problemas** encontrados.

2. **Implementação**

   * **O que foi feito:** Descrição de como ocorreu a implementação, com uma explicação breve da parte técnica (ex.: arquivos `.yml`, scripts Terraform).
   * **Desafios e soluções:** Problemas enfrentados e como foram resolvidos.
     *Exemplo:*

     > Durante a reorganização das páginas da wiki, diversos links internos quebraram. Foi necessário revisar manualmente cada link e garantir seu correto funcionamento.

3. **Justificativas**

   * **Tecnologias escolhidas:** Comparativo breve entre tecnologias alternativas e os motivos da escolha.
     *Exemplo:*

     > Preferimos o PostgreSQL por seus recursos avançados, como índices eficientes, transações complexas e melhor escalabilidade.
   * **Decisões de arquitetura:** Justificativas técnicas das escolhas feitas.
     *Exemplo:*

     > Optamos pelo PostgreSQL devido ao suporte a extensões, recursos de otimização de consultas e compatibilidade com ferramentas open source.

---

<a id="secao2"></a>

### 2ª Seção: **Desenvolvimento**

**Foco:** Como a equipe constrói e mantém o produto.

1. **Regras de Desenvolvimento**

   * **Padrões de código:** Convenções adotadas (ex.: padrão de commits, nomenclatura de branches e variáveis).
   * **Fluxo de branches:** Diagrama exemplificando o fluxo de trabalho.

     ```
      Feature1 --> Sprint1
      Merge -> Feature2 --> Sprint1
      Merge -> Feature3 --> Sprint1
      Sprint1 -> Merge -> Main
     ```

2. **Práticas e Ferramentas**

   * Tecnologias, IDEs, pipelines de CI/CD, ferramentas de testes e integração.

---

<a id="secao3"></a>

### 3ª Seção: **Conclusão**

Resumo geral do que foi aprendido com a implementação de DevOps, **principais benefícios obtidos e lições aplicadas nos processos da equipe.**