# 1. Introdução

Este documento apresenta a função de Database no ambiente DevOps da Equipe Neo Horizon, assegurando consistência, clareza e facilidade de manutenção das estruturas do Data Warehouse (DW). O objetivo é detalhar responsabilidades, atividades, ferramentas e decisões técnicas, em conformidade com o padrão de documentação definido no GitWiki.

<a id="secao2"></a>

# 2º Seção: **DevOps**

## 2.1 **Visão Geral**  
   O DevOps deste projeto foi concebido para garantir controle das mudanças, padronização e integração estável do Data Warehouse (DW).  
   
###  **Conceito aplicado**  
  - **Controle de versões do DW**: As modificações realizadas nas estruturas do DW são registradas manualmente, permitindo rastreabilidade e acompanhamento da evolução ao longo do tempo.

  - **Integração e compatibilidade**: A documentação das versões assegura que o DW permaneça alinhado com os demais sistemas — front-end, back-end e fluxos de ETL — evitando conflitos e garantindo consistência no ambiente.

### **Objetivo**
Controlar as mudanças no DW com precisão, permitindo reversão, rastreabilidade e auditoria de versões, sem comprometer outros componentes da aplicação.

### **Implementação**

**Sprint 1:** Scripts aplicados manualmente, com gerenciamento via branches.  
**Sprint 2:** -  
**Sprint 3:** -

### **Desafios e soluções:**

- **Desafio:** - 
  - **Solução:** -

- **Desafio:** - 
  - **Solução:** -

### Justificativas

...

### Decisões de arquitetura
...

---

<a id="secao3"></a>

## 3º Seção: **Produto**

### Regras de Desenvolvimento

- Todas as alterações devem ser versionadas obrigatoriamente.
- Utilizando uma convenção de nomes padronizada, como `v1.0.sql`.

### Solução do Produto

O Data Warehouse foi estruturado para consolidar informações de diversas origens do sistema, convertendo-as em modelos de análise mais eficientes, com foco no desempenho e na rastreabilidade.

### Diagrama de arquitetura e compatibilidades

> Versão V1.0 | Data do deploy: 28/09/2025

* <a href="https://github.com/FatecNeoHorizon/API_5S/blob/sprint-1/docs/Data%20Warehouse/V1.0/BancoModelagem.png">Diagrama Estrela</a>
* <a href="https://github.com/FatecNeoHorizon/API_5S/blob/sprint-1/docs/script_sql.txt">Script SQL</a>
* <a href="https://github.com/FatecNeoHorizon/API_5S/blob/sprint-1/docs/Data%20Warehouse/V1.0/script_tabelas.txt">Insert SQL</a>
* <a href="https://github.com/FatecNeoHorizon/API_5S/tree/sprint-1/docs/wireframe">Wireframe</a>
* <a href="https://github.com/FatecNeoHorizon/API_5SEM_FRONTEND/tree/sprint-1">Front-end</a>
* <a href="https://github.com/FatecNeoHorizon/API_5SEM_BACKEND/tree/sprint-1">Back-end</a>

---

<a id="secao3"></a>

## 4º Seção: **Resultados**

### Resultados
