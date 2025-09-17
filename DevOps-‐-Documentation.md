#  Padrão de Documentação - Equipe Neo Horizon

## Introdução

Este documento define o **padrão de documentação** utilizado pela **Equipe Neo Horizon** no **GitHub Wiki**, com o objetivo de garantir **consistência**, **clareza** e **facilidade de manutenção**.

A documentação do projeto será feita no **GitWiki** descrevendo todo o processo de desenvolvimento do produto usando o SCRUM, divido em paginas dentro da **GitWiki**. Cada página do Wiki será focada em um tópico específico, conforme descrito nas próximas seções do documento.

A documentação abrange todo o ciclo do projeto: o que será feito, como será feito, quais tecnologias e processos serão utilizados. 

 - **[1º Seção - DevOps](#secao1)**
 - **[2º Seção - Produto e Desenvolvimento](#secao2)**
 - **[3º Seção - Entregas do Produto](#secao3)**

---

## Estrutura Geral

<a id="secao1"></a>
### 1º Seção: **DevOps**
**Foco:** Processos, ferramentas e decisões técnicas.

Esta seção será dedicada à documentação relacionada à implementação de práticas DevOps pela equipe, cada membro dentro da equipe Neo Horizon tem sua responsabilidade no DevOps e terá uma pagina dedicada para sua parte da implementação mostrando como será feito esse processo dentro da equipe.

####  Divisão da Pagina:

1. **Visão Geral**
   - **Objetivo:** Explicar o conceito da prática de DevOps e quais seriam as qualidade e importâncias da implementação desse processo dentro da equipe (ex: CI/CD, IaC, Testes Automatizados).

   - **Relevância para o projeto:** Descrever a importância e impacto da prática no contexto do projeto, como quais foram os pros e contras da implementação dentro da equipe, também descrever quais foram as dificuldades e problemas, caso houver, dentro do processo.

2. **Implementação**
   - **O que foi feito:** Explicação de como foi feito a implementação dentro do grupo junto de uma explicação básica e breve de como é a implementação técnica dentro do processo da equipe(ex: arquivos `.yml`, scripts Terraform).

   - **Desafios e soluções:** Problemas enfrentados e como foram resolvidos. 
 
     *Exemplo:*  
     > Durante a reorganização das páginas da wiki, diversos links internos quebraram. Foi necessário revisar manualmente cada link e garantir que não estivessem quebrados, assegurando seu funcionamento correto.

3. **Justificativas**
   - **Tecnologias Escolhidas:** Comparativo breve entre tecnologias alternativas, quais as diferenças entre elas.  

     *Exemplo:*  
     > Preferimos o PostgreSQL por seus recursos avançados, como índices eficientes, transações complexas e melhor escalabilidade.
   - **Decisões de Arquitetura:** Justificativas técnicas das escolhas feitas.  
     *Exemplo:*  
     > Optamos pelo PostgreSQL devido ao suporte a extensões, recursos de otimização de consultas e maior compatibilidade com ferramentas open source.

---

<a id="secao2"></a>
### 2º Seção: **Produto & Desenvolvimento**
**Foco:** Regras do time e detalhes técnicos do produto, como padrões e fluxos de braches para que todo o projeto tenha um padrão e possa ser seguido e visualizado sem problemas por toda a equipe.

####  Páginas da seção:

1. **Regras de Desenvolvimento**
   - **Padrões de Código:** Convenções adotadas por toda a equipe de desenvolvimento(ex: padrão de commits, nomenclaturas).
   - **Fluxo de Branches:** Este diagrama ilustra um exemplo de fluxo de trabalho de branches. Ele mostra como a equipe pode trabalhar de forma organizada, desenvolvendo funcionalidades em branches separadas e integrando-as posteriormente à branch principal (Main) ao final da sprint, garantindo que as alterações sejam implementadas sem conflitos.
     ```
      Feature1 --> Sprint1
      Merge -> Feature2 --> Sprint1
      Merge ->  Feature3 --> Sprint1
      Sprint1 ->  Merge -> Main
     ```

2. **Solução do Produto**
   - **Visão geral do problema e solução encontrada.**  

     - **Contexto do Problema:** Descreva em 2-3 linhas o cenário onde o problema ocorre e quem é afetado.
     - **Problema:** Especifique de forma clara qual é o desafio enfrentado ou a falha existente.
     - **Objetivo da Solução:** Explique o que a equipe pretende resolver com o projeto.
     - **Solução Proposta:** Resuma como a solução foi implementada (tecnologias, arquitetura, diferencial).
     - **Benefícios Esperados:** Liste rapidamente os impactos positivos da solução (ex: mais desempenho, menos falhas).

---


<a id="secao3"></a>

### 3º Seção: Entregas do Produto

**Descrição:** Esta seção documenta as entregas que marcaram momentos significativos do projeto, destacando funcionalidades desenvolvidas, melhorias implementadas e aprendizados adquiridos. Cada entrega é organizada por sprint ou período, permitindo acompanhamento claro da evolução do projeto.

#### **Entregas por Sprint**

* **Sprint 1 – MVP**

  * US-01: \[Funcionalidade]
  * US-02: \[Funcionalidade]

* **Sprint 2 – Melhorias e Novidades**

  * US-03: \[Funcionalidade]
  * US-04: \[Funcionalidade]

* **Sprint 3 – Correções e Monitoramento**

  * US-05: \[Funcionalidade]
  * US-06: \[Funcionalidade]

#### **Plano de Escalabilidade**

O planejamento do ambiente deve garantir que a configuração atual atenda à demanda inicial, mas também seja flexível para evolução futura com mínima refatoração.
Para atender ao crescimento previsto, recomenda-se que a equipe considere:

* Exemplo: O exemplo deve ser preenchido conforme a função de cada integrante.

Este planejamento serve como guia para estruturar o ambiente atual de forma escalável, sem definir soluções específicas, permitindo adaptação conforme o crescimento da base de usuários.

#### **Conclusão**

Resumo geral do que foi aprendido com a implementação do DevOps, principais benefícios obtidos e próximos passos para evolução da prática.


