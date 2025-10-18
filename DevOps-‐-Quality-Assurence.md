# 🔍 Processo de DevOps voltado à Etapa de QA

## 🎯 Objetivo
Definir o processo de DevOps aplicado à etapa de **Quality Assurance (QA)**, garantindo integração contínua, validação automatizada e padronização das entregas antes da liberação para o ambiente de produção.

---

## 🧩 Fluxo de QA

1. **Commit e Push do Código**
   - O desenvolvedor realiza o commit e o push para o repositório principal.
   - O pipeline de CI é acionado automaticamente.

2. **Build e Testes Automatizados**
   - O sistema executa a build do projeto.
   - São rodados testes automatizados (unitários, integração e/ou E2E, conforme aplicável).

3. **Deploy Automático em Ambiente de QA**
   - O build aprovado é implantado automaticamente no ambiente de QA.
   - Logs e métricas são gerados e armazenados para auditoria e rastreabilidade.

4. **Validação de QA**
   - O time de QA executa testes manuais e/ou automatizados complementares.
   - Verificações incluem performance, usabilidade e integridade dos dados.

5. **Feedback e Correções**
   - Caso sejam encontrados erros, o build é rejeitado e retornado ao time de desenvolvimento.
   - Em caso de aprovação, o build é marcado como “Aprovado para Produção”.

---

## ✅ Critérios de Aprovação

Um build será **aprovado** se atender aos seguintes requisitos:
- Todos os testes automatizados foram executados com sucesso.
- Não há falhas críticas ou bloqueantes identificadas em QA.
- Todos os critérios de aceitação definidos para a release foram cumpridos.
- A documentação de testes e logs foi gerada corretamente.

---

## ❌ Critérios de Rejeição

Um build será **rejeitado** se:
- Qualquer teste automatizado falhar.
- Existirem falhas críticas não resolvidas.
- Houver inconsistência entre o ambiente de QA e o esperado para produção.
- O deploy gerar erros de configuração, compilação ou performance.

---

## 🧠 Responsabilidades

| Função | Responsabilidades |
|--------|--------------------|
| **Desenvolvedor** | Corrigir erros apontados em QA, garantir cobertura de testes e versionamento correto do código. |
| **QA** | Executar validações manuais e automatizadas, registrar evidências e definir aprovação/rejeição do build. |
| **Scrum Master** | Garantir que o processo esteja sendo seguido e que o fluxo de QA esteja integrado ao pipeline de CI/CD. |

---

## ⚙️ Integração com o CI/CD

- O processo de QA é acionado automaticamente após o build.
- O pipeline valida o código com testes automatizados antes do deploy.
- A liberação para produção depende da aprovação formal do QA no pipeline.
- Logs, métricas e relatórios de teste ficam armazenados para auditoria.

---

## 📘 Status do Processo

- ✅ Processo de QA **definido, validado e documentado**.  
- ✅ Critérios de aprovação e rejeição **claros e alinhados com o time de QA**.  
- ✅ Processo **pronto para implementação** no pipeline de CI/CD.

---
