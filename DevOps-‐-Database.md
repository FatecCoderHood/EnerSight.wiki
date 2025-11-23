## 1. Introdução

Este documento descreve a função Database dentro do processo de Continuous Integration (CI) no ambiente DevOps da Equipe Neo Horizon.

O objetivo é detalhar práticas, atividades e ferramentas utilizadas para garantir que o banco de dados (Data Warehouse) passe por versionamento, auditoria e integrações estáveis durante o fluxo contínuo de desenvolvimento até a entrega.

No contexto do DevOps, a Integração Contínua assegura que as migrações do banco de dados sejam aplicadas de forma automática, padronizada e rastreável em todos os ambientes, mantendo alinhamento com backend, frontend e ETL.

<a id="secao1"></a>

### 1.1 Definição de Conceitos e Benefícios do Versionamento do Database

Dentro da função de Database, o processo de Integração Contínua apoia o controle, a evolução e a estabilidade das estruturas do banco de dados. Isso garante que todas as mudanças de schema, modelagem e Data Warehouse sejam integradas ao projeto de forma consistente e previsível.

Principais benefícios:
- Rastreabilidade completa das mudanças estruturais do banco.
- Padronização das versões do schema relacional e do Data Warehouse.
- Automação das alterações utilizando Liquibase para aplicar migrações.
- Redução de erros manuais, evitando divergências entre ambientes.
- Evolução segura do modelo estrela e das tabelas operacionais.
- Consistência entre equipes, já que backend, frontend e ETL consomem estruturas alinhadas.

---

<a id="secao2"></a>

## 2. Database em DevOps 

### 2.1 Conceitos
As atividades relacionadas ao banco de dados são organizadas em fluxos automatizados que promovem confiabilidade, repetibilidade e padronização das mudanças.

- **Pipeline de versionamento das estruturas:** Aplica automaticamente todas as alterações registradas em changelogs Liquibase, garantindo que as versões sejam validadas e documentadas.
- **Pipeline de alinhamento entre modelos:** Assegura que o banco relacional e o Data Warehouse evoluam juntos conforme as entregas das sprints, incluindo aplicação de DDLs e validação do modelo estrela.
- **Pipeline de consistência das versões:** Mantém histórico e repetibilidade por meio de arquivos YAML e scripts versionados, garantindo que qualquer ambiente possa ser replicado com fidelidade.

### 2.2 Implementação

- Somente devem ser commitados testes já validados e executando corretamente.
- Testes de integração relacionados a features ainda não finalizadas devem ser mantidos em branches intermediárias.
- A branch main deve permanecer sempre estável e sempre com código testado.