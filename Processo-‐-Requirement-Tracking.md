# Rastreabilidade de Requisitos

---

# Matriz de Rastreabilidade de Requisitos

## 1. Objetivo

A Matriz de Rastreabilidade de Requisitos tem como objetivo estabelecer uma relação entre os requisitos funcionais e não funcionais do EnerSight, os itens do Product Backlog, as atividades de desenvolvimento e os critérios de validação.

Essa matriz permite acompanhar a implementação dos requisitos, identificar funcionalidades sem itens de desenvolvimento associados, analisar impactos de alterações e verificar se os requisitos especificados foram contemplados nas entregas do projeto.

## 2. Legenda

| Status | Descrição |
|---|---|
| Rastreado | Existe um item de backlog diretamente relacionado ao requisito. |
| Parcial | Existe um item relacionado, porém ele não contempla necessariamente todos os aspectos do requisito. |
| Não rastreado | Não foi identificado um item específico no Product Backlog para o requisito. |

---

## 3. Rastreabilidade dos Requisitos Funcionais

| ID | Requisito | Item de Backlog | Rastreabilidade | Critério de Validação |
|---|---|---|---|---|
| RF01 | Cadastro, autenticação e controle de acesso | [ES-21 – User Management](https://coderhood.atlassian.net/browse/ES-21) | Parcial | Validar cadastro de usuários, criação com status PENDING, autenticação, bloqueio de usuários não aprovados e controle de acesso. |
| RF02 | Gerenciamento administrativo de usuários | [ES-21 – User Management](https://coderhood.atlassian.net/browse/ES-21) | Parcial | Validar consulta, aprovação, rejeição com justificativa, gerenciamento de perfis, privilégios administrativos e tratamento de dados pessoais. |
| RF03 | Gerenciamento de termos, declarações e consentimentos | Não identificado | Não rastreado | Validar apresentação dos Termos de Uso e Aviso de Privacidade, registro de aceite, versionamento e revogação de consentimentos opcionais. |
| RF04 | Direitos dos titulares e solicitações de privacidade | Não identificado | Não rastreado | Validar mecanismos de solicitação de acesso, correção, anonimização ou exclusão de dados pessoais, quando aplicável. |
| RF05 | Registro de eventos e acesso aos logs | [ES-22 – Auditing and Logging](https://coderhood.atlassian.net/browse/ES-22) | Rastreado | Validar registro de operações críticas, identificação de eventos, consulta restrita a administradores e rastreabilidade das atividades. |
| RF06 | Coleta automática e manual de dados ANEEL | [ES-23 – Data Collection and Processing](docs/Data%20collection%20and%20processing.md) | Rastreado | Validar execução automática periódica e execução manual autorizada da coleta de dados públicos da ANEEL. |
| RF07 | Validação, processamento e armazenamento dos dados coletados | [ES-23 – Data Collection and Processing](docs/Data%20collection%20and%20processing.md) | Rastreado | Validar estrutura e formato dos arquivos, normalização, rejeição de dados inválidos, rastreabilidade dos lotes e prevenção de duplicidades. |
| RF08 | Preservação histórica e consistência dos dados | ES-23 – Data Collection and Processing; ES-22 – Auditing and Logging | Parcial | Validar preservação de dados históricos, registros de processamento, consistência das informações e comportamento em reprocessamentos e restaurações. |
| RF09 | Visualização analítica e ranking operacional | [ES-19 – Performance Ranking](https://coderhood.atlassian.net/browse/ES-19) | Rastreado | Validar tabela analítica, indicadores DEC, DEC limite, FEC, FEC limite, filtros, ordenação e identificação de regiões próximas ou acima dos limites regulatórios. |
| RF10 | Visualização geográfica dos indicadores operacionais | [ES-20 – Heatmap](https://coderhood.atlassian.net/browse/ES-20) | Rastreado | Validar mapa de calor DEC/FEC, filtros geográficos e temporais, seleção de indicadores, legenda e interpretação visual da criticidade. |

---

## 4. Rastreabilidade dos Requisitos Não Funcionais

| ID | Requisito | Item de Backlog | Rastreabilidade | Critério de Validação |
|---|---|---|---|---|
| RNF01 | Segurança e proteção de credenciais | ES-21 – User Management | Parcial | Validar armazenamento seguro de senhas, provisionamento seguro do administrador inicial e ausência de credenciais em código-fonte. |
| RNF02 | Controle de acesso e confidencialidade | ES-21 – User Management; ES-22 – Auditing and Logging | Parcial | Validar restrições de acesso por perfil, proteção de dados e acesso administrativo controlado. |
| RNF03 | Conformidade com LGPD e minimização de dados | ES-21 – User Management | Parcial | Validar coleta mínima de dados, transparência, finalidade do processamento e tratamento adequado de informações pessoais. |
| RNF04 | Integridade e rastreabilidade | ES-22 – Auditing and Logging; ES-23 – Data Collection and Processing | Parcial | Validar rastreabilidade de ações críticas, registros históricos e integridade dos dados processados. |
| RNF05 | Proteção de dados em logs | [ES-22 – Auditing and Logging](https://coderhood.atlassian.net/browse/ES-22) | Parcial | Validar que logs não armazenem senhas, tokens, segredos ou dados pessoais desnecessários. |
| RNF06 | Retenção e descarte de dados | Não identificado | Não rastreado | Validar políticas de retenção e descarte de logs, backups e registros de consentimento. |
| RNF07 | Consistência entre backup e anonimização | Não identificado | Não rastreado | Validar restauração de backups sem reativação indevida de dados anonimizados ou excluídos. |
| RNF08 | Simplicidade operacional e manutenibilidade | ES-19; ES-20; ES-21; ES-22; ES-23 | Parcial | Validar separação lógica dos componentes, facilidade de manutenção, operação simplificada e custos compatíveis com o escopo. |
| RNF09 | Disponibilidade básica e escalabilidade | Não identificado | Não rastreado | Validar comportamento com volume inicial previsto e possibilidade de evolução da infraestrutura sem comprometer funcionalidades essenciais. |
| RNF10 | Usabilidade mínima | ES-19; ES-20; ES-21; ES-22 | Parcial | Validar clareza, objetividade e facilidade de utilização das interfaces de consulta, cadastro e administração. |
| RNF11 | Desempenho mínimo das consultas analíticas | [ES-19 – Performance Ranking](https://coderhood.atlassian.net/browse/ES-19) | Parcial | Validar desempenho de consultas, filtros e ordenações considerando o volume inicial de dados. |
| RNF12 | Clareza da ordenação e interpretação | [ES-19 – Performance Ranking](https://coderhood.atlassian.net/browse/ES-19) | Rastreado | Validar apresentação dos critérios de ordenação e interpretação dos indicadores apresentados. |
| RNF13 | Separação entre dados analíticos e dados pessoais | [ES-19 – Performance Ranking](https://coderhood.atlassian.net/browse/ES-19) | Rastreado | Validar que o ranking utiliza dados públicos e agregados da ANEEL, sem depender ou exibir informações pessoais dos usuários. |
| RNF14 | Desempenho mínimo da visualização geográfica | [ES-20 – Heatmap](https://coderhood.atlassian.net/browse/ES-20) | Parcial | Validar desempenho de renderização do mapa e aplicação dos filtros com o volume inicial de dados previsto. |
| RNF15 | Clareza visual e interpretabilidade | [ES-20 – Heatmap](https://coderhood.atlassian.net/browse/ES-20) | Rastreado | Validar presença de legenda, escala visual compreensível e diferenciação dos níveis de criticidade. |
| RNF16 | Separação entre dados geográficos analíticos e dados pessoais | [ES-20 – Heatmap](https://coderhood.atlassian.net/browse/ES-20) | Rastreado | Validar que a visualização geográfica utiliza exclusivamente dados públicos, agregados e geográficos da rede elétrica. |

---

## 5. Rastreabilidade entre Product Backlog e Requisitos

Esta seção permite visualizar o caminho inverso, identificando quais requisitos são atendidos por cada item de backlog.

| Item | User Story | Requisitos Relacionados |
|---|---|---|
| [ES-19](https://coderhood.atlassian.net/browse/ES-19) | Performance Ranking | RF09, RNF11, RNF12, RNF13 |
| [ES-20](https://coderhood.atlassian.net/browse/ES-20) | Heatmap | RF10, RNF14, RNF15, RNF16 |
| ES-23 | Data Collection and Processing | RF06, RF07, RF08, RNF04 |
| [ES-21](https://coderhood.atlassian.net/browse/ES-21) | User Management | RF01, RF02, RNF01, RNF02, RNF03, RNF08, RNF10 |
| [ES-22](https://coderhood.atlassian.net/browse/ES-22) | Auditing and Logging | RF05, RF08, RNF02, RNF04, RNF05 |
| [ES-25](https://coderhood.atlassian.net/browse/ES-25) | Forecasting Agent | Não possui requisito formal identificado na especificação atual |

---

## 6. Requisitos sem rastreabilidade direta

A análise da matriz identificou requisitos que ainda não possuem uma User Story ou item específico no Product Backlog.

| ID | Requisito | Recomendação |
|---|---|---|
| RF03 | Termos, declarações e consentimentos | Criar item de backlog específico para gerenciamento de termos, versionamento e consentimentos. |
| RF04 | Direitos dos titulares e solicitações de privacidade | Criar item de backlog para gerenciamento de solicitações relacionadas aos direitos dos titulares. |
| RNF06 | Retenção e descarte de dados | Criar atividade técnica para definição e implementação das políticas de retenção e descarte. |
| RNF07 | Consistência entre backup e anonimização | Criar atividade técnica para garantir consistência entre restaurações e dados anonimizados. |
| RNF09 | Disponibilidade básica e escalabilidade | Criar atividades técnicas relacionadas à infraestrutura, monitoramento, capacidade e escalabilidade. |

---

## 7. Considerações

A Matriz de Rastreabilidade demonstra a relação entre a especificação dos requisitos do EnerSight e os itens definidos no Product Backlog.

A existência de rastreabilidade facilita o acompanhamento do desenvolvimento, permite identificar funcionalidades contempladas ou pendentes e contribui para a validação das entregas de acordo com os requisitos estabelecidos.

Os requisitos classificados como parcialmente rastreados devem ser revisados durante o refinamento das User Stories, garantindo que todos os aspectos especificados sejam contemplados nos critérios de aceitação e nos testes.

Os requisitos classificados como não rastreados representam pontos que devem ser avaliados pela equipe para inclusão no Product Backlog, priorização ou formalização como atividades técnicas.

A matriz deve ser atualizada continuamente conforme novos requisitos, User Stories, tarefas, testes e entregas sejam adicionados ou modificados no projeto.