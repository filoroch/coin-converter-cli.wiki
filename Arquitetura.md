A ideia do projeto como um todo é ampliar o conceito de modularidade com orientação a objetos, permitindo que independente de qual api, qual lib de conversão e qualquer outro entidade externa, o código precisa funcionar normalmente.

Toda a construção do projeto se concentra em três grandes módulos/classes:
- Classes de conexão -> responsável por configurar a conexão, construir os endpoints, chama-los e retornar o corpo
- Classes de parsing/tratamento -> responsável por tratar o retorno da conexão de forma clara, permitindo tratar de diferentes formas
- Classes de calculo e operações de conversão -> feature principal do sistema, precisa prover ao programa `Main`, uma forma do usuario poder converter os valores

## Relação de classes (conceitual)
```mermaid
classDiagram 
    
    class Main{
        + Connection connect
        + Parsing parsing
        + Convert convert
        +run() 
    }
    
    namespace Parsing{
        class ParseJON{

        }
    }
    
    namespace Converter{
        class Convert{
            +String baseCoin
            +String targetCoin
            +Double valueToConvert
            +Double convertCoinToCoin(valueToConvert)
        }
    }

    namespace ConnectApi{
        class Connection{
            <<abstract>>
            +String baseUrl
            +String apiToken
            +String url = baseUrl + apiToken
            +void tryConnect()
        }

        class IApiEndpoints{
            +getCoinComparatorTax()
            +getCoinComparatorToCoin()
        }

        class ExchangeRateConnection{
            +String baseUrl
            +String apiToken
            +String url = baseUrl + apiToken
            +void tryConnect() forma de conectar usando ExchangeRate
            +void getCoinComparatorTax() 
            +void getCoinComparatorToCoin()
        }

        class GenericApiRateConnection{

        }
    }

    Connection <|-- "extends" ExchangeRateConnection
    Connection <|-- "extends" GenericApiRateConnection
    IApiEndpoints <.. "implements" ExchangeRateConnection
    IApiEndpoints <.. "implements" GenericApiRateConnection
    
```

## Classes de conexão
```mermaid
classDiagram 
    Connection <|-- "extends" ExchangeRateConnection
    Connection <|-- "extends" GenericApiRateConnection
    IApiEndpoints <.. "implements" ExchangeRateConnection
    IApiEndpoints <.. "implements" GenericApiRateConnection

    class Connection{
        <<abstract>>
        +String baseUrl
        +String apiToken
        +String url = baseUrl + apiToken
        +void tryConnect()
    }

    class IApiEndpoints{
        +getCoinComparatorTax()
        +getCoinComparatorToCoin()
    }

    class ExchangeRateConnection{
        +String baseUrl
        +String apiToken
        +String url = baseUrl + apiToken
        +void tryConnect() forma de conectar usando ExchangeRate
        +void getCoinComparatorTax() 
        +void getCoinComparatorToCoin()
    }

    class GenericApiRateConnection{

    }
```
Essas classes são responsáveis por configurar a Api que sera usada para fazer o Rate, bem como configurar os endpoints base que elas devem ter obrigatoriamente. O objetivo principal é desacoplar a responsabilidade da classe da Api de ter que configurar conexão, construir endpoints e requisitar, mas quebrar em partes menores, permitindo que caso novas conexões surjam ou novos endpoints, sejam adicionados aos poucos. Open Closed Principle