# Testes de Integração (Integrated Tests)

<a id="topico1"></a>

## 1. Introdução

Os **testes de integração** têm como objetivo validar se as diferentes partes do sistema funcionam corretamente quando operam juntas, garantindo a comunicação adequada entre módulos e a coerência das regras de negócio.

Diferentemente dos testes unitários, que analisam funções isoladas, os testes integrados verificam a interação entre componentes como o **Backend**, o **ETL** e o **Frontend**, assegurando que todo o ecossistema trabalhe de forma harmônica e estável.

### Objetivos:

* Verificar a comunicação entre Frontend, Backend e ETL;  
* Garantir que os endpoints REST do backend sejam corretamente consumidos;  
* Validar fluxos completos de extração, processamento e exibição de dados;  
* Antecipar falhas de integração e reduzir retrabalho em deploys;  
* Manter consistência e estabilidade no pipeline DevOps (CI/CD).  

<a id="topico2"></a>

## 2. Aplicação no Projeto

Os testes de integração serão aplicados **ao projeto como um todo**, abrangendo todos os repositórios — **ETL**, **Backend** e **Frontend** — para validar o fluxo de dados completo entre as camadas e garantir que a comunicação entre elas atenda às regras de negócio e aos contratos de integração.

Um **único desenvolvedor** será designado como **responsável técnico pelos testes de integração de todo o projeto**, escolhido com base no critério de **maior conhecimento técnico geral** sobre o sistema e suas interdependências. Este profissional ficará encarregado de **criar, manter e revisar** os testes, assegurando que as implementações cubram cenários reais e reflitam fielmente os requisitos de negócio.

## 2.1. Estrutura e Etapas

1. **Designação do responsável único**:
   - Um desenvolvedor com domínio global sobre o projeto (ETL, Backend e Frontend) será responsável pela criação e manutenção dos testes de integração.
   - Ele definirá a padronização, cenários e convenções de escrita dos testes para todo o ecossistema.

2. **Criação dos testes de integração**:
   - Serão implementados em todas as camadas (ETL, API e Interface) e organizados em arquivos com o prefixo `Integration_...`, para facilitar rastreamento e identificação.
   - Os testes cobrirão tanto cenários de sucesso quanto falhas simuladas, dados inválidos e fluxos incompletos.

3. **Revisão e validação dos testes**:
   - O QA e o revisor técnico do projeto validarão periodicamente os testes, garantindo qualidade e alinhamento com os requisitos de negócio.
   - As execuções dos testes ocorrerão automaticamente durante o processo de *Pull Request*.

4. **Integração com o pipeline DevOps (CI/CD)**:
   - Os testes serão executados automaticamente via **GitHub Actions**, garantindo que cada alteração passe por validação completa.
   - Logs e relatórios de cobertura serão armazenados e disponibilizados no painel DevOps.

## 2.2. Tecnologias e Ferramentas

| Camada | Linguagem | Framework de Teste | Ferramentas Complementares |
|--------|------------|--------------------|----------------------------|
| **ETL** | Python | `pytest` | `unittest.mock`, `pytest-httpserver`, `coverage.py` |
| **Backend** | Java (Spring Boot) | `JUnit 5` | `Mockito`, `Testcontainers`, `Jacoco` |
| **Frontend** | JavaScript/TypeScript (React) | `Jest` + `React Testing Library` | `MSW (Mock Service Worker)` |

## 2.3. Foco e Regras de Negócio Validadas

Os testes de integração terão como foco validar as **regras de negócio** e os **fluxos críticos** que cruzam mais de uma camada do sistema.

1. **Validação de entradas e saídas**:  
   Garantir que campos obrigatórios, tipos e formatos estejam corretos ao longo de todo o fluxo.  

2. **Deduplicação e consistência**:  
   Assegurar que registros duplicados sejam tratados adequadamente, tanto na extração quanto na carga de dados.  

3. **Contratos entre camadas**:  
   Validar que o formato e os nomes dos campos trafegando entre o ETL, Backend e Frontend estejam padronizados e compatíveis.  

4. **Tratamento de exceções**:  
   Simular falhas de rede, timeouts, entradas inválidas e erros de comunicação para validar a resiliência do sistema.  

5. **Fluxos ponta a ponta**:  
   Executar testes completos, do dado de entrada até a exibição na interface, confirmando que o sistema trabalha em coerência com as regras de negócio.  

## 2.4. Critérios de Qualidade e Cobertura

- **Cobertura mínima obrigatória:** 80% de classes e métodos críticos.  
- **Execução automatizada:** em cada *commit* ou *pull request*.  
- **Falhas bloqueantes:** qualquer teste de integração com falha interrompe o deploy.  
- **Monitoramento contínuo:** indicadores de cobertura e falhas visíveis no painel DevOps.  

## 3. Tecnologias Utilizadas

- **JUnit 5**  
- **Spring Boot Test**  
- **Banco de Dados H2 (em memória)**  
- **pytest**  
- **Jest**  
- **React Testing Library**  
- **Mock Service Worker (MSW)**  
- **Jacoco / Coverage.py**  
- **GitHub Actions (CI/CD)**  

