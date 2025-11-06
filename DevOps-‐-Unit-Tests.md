# Testes Unitários

# Introdução

Teste unitário é uma prática de DevOps que testa **unidades de código**, pondo-as à prova através de mocks e simulações e validando se houve retorno do resultado esperado. Seu objetivo é garantir qualidade e consistência da aplicação e facilitar futuras manuteções. 

# Aplicação do Teste Unitário


A unidade a ser testada no projeto é a **classe**. Seu processo de aplicação se dará da seguinte forma:

## 1. Criação dos casos teste pelo desenvolvedor

### Testes unitários onde há lógica, não onde há infraestrutura.

Serão priorizadas para cobertura de teste unitário os seguintes tipos de classe:
- regra de negócio (domínio)
- serviço
- utilitárias

Na reunião de planejamento serão definidas quais as classes serão cobertas por teste. 

## 2. Criação dos casos teste pelo desenvolvedor 

O Desenvolvedor isolará classes e testará funcionalidades seguindo as seguintes práticas: 

**Given** - (Dado que): o contexto inicial <br>
**When**  - (Quando): o método ou ação é executado <br>
**Then**  - (Então): verificamos o resultado esperado <br>

Exemplo:

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculadoraTest {

    Calculadora calc = new Calculadora();

    @Test
    void deveSomarDoisNumerosCorretamente() {
        // Given (Dado que)
        int a = 5;
        int b = 3;

        // When (Quando)
        int resultado = calc.somar(a, b);

        // Then (Então)
        assertEquals(8, resultado);
    }
}
```

## 2. Verificação de Cobertura e Qualidade
Através da integração com SonarCloud, será analisada a cobertura do código pelos testes criados. 

## 3. Revisão de Pull Request
Está habilitado um critério junto ao CI que não permite a realização do merge sem que testes tenham sido aprovados.

O responsável pela revisão da tarefa fará a análise do cenário testado e retornará ao desenvolvedor se está aprovada e apta para merge ou se há necessidade de correção ou refatoração.

# Ferramentas Back-End (Java Spring Boot)

- **JUnit 5** → framework base.  
- **Mockito** → criação de mocks para dependências.  

# Ferramentas Front-End (React)

- **Jest** → executor de testes.  

# Ferramentas ETL (Python)

- **PyTest** → executor de testes.  

# Ferramentas Auxiliares

### Extensão Análise de Cobertura

Instalar extensão [Coverage Gutters](https://marketplace.visualstudio.com/items?itemName=ryanluker.vscode-coverage-gutters) no VsCode. Seu papel é auxiliar na cobertura e validação dos testes.
