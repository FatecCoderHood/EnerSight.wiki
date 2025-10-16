# Testes Unitários

## Introdução

Teste unitário é uma prática de DevOps que testa **unidades de código**, pondo-as à prova através de mocks e simulações e validando se houve retorno do resultado esperado. Seu objetivo é garantir qualidade e consistência da aplicação e facilitar futuras manuteções. 

## Metas do Testes Unitários no Projeto

Estamos realizando o monitoramento de nossa aplicação através do SonarCloud e uma das nossas metas diretas de nosso Quality Gate sendo atendida pelo Teste Unitário é garantir ao final da aplicação **cobertura de código >=40%**


## Aplicação do Teste Unitário

Em nosso projeto a unidade testada é a **classe**. Seu processo de aplicação se dará da seguinte forma:

### 1. Criação dos casos teste pelo desenvolvedor 

Desenvolvedor isolará classes e testará comportamento esperando seguindo as seguintes práticas 

**Given** - (Dado que): o contexto inicial <br>
**When**  - (Quando): o método ou ação é executado <br>
**Then**  - (Então): verificamos o resultado esperado <br>

### 2. Verificação de Cobertura e Qualidade
Através da integração com SonarCloud, será analisada a cobertura do código pelos testes criados. 

### 3. Revisão de Pull Request
O responsável pela revisão da tarefa fará a análise do cenário testado e retornará ao desenvolvedor se está aprovada e apta para merge ou se há necessidade de correção ou refatoração.


## Ferramentas Back-End (Java Spring Boot)

<!-- No back-end, os testes unitários validam **regras de negócio, serviços e controladores** de forma isolada.  
Eles não dependem do banco real, usando **mocks** e **stubs**.
 -->
- **JUnit 5** → framework base.  
- **Mockito** → criação de mocks para dependências.  
- **Spring Test** → suporte para testes de controllers e contexto Spring.  

## Ferramentas Front-End (React)

<!-- No front-end, os testes unitários validam **componentes, hooks e funções utilitárias**.  
Eles asseguram que a interface e a lógica do cliente funcionem conforme esperado. -->

- **Jest** → executor de testes.  
