# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG4 – Diagrama de Sequência de Projeto e Padrões GRASP


## 1. Escopo

O caso de uso escolhido é o Iniciar aluguel (desbloquear bicicleta), definido no TG1 como o caso de uso crítico do sistema. O diagrama de sequência de projeto detalha a operação de sistema iniciarAluguel, ciclistaId, codigoQR, que o aplicativo dispara depois que o ciclista escaneia o QR Code.

|Situação |
|---|
| Bicicleta indisponível |
| Pendência, bloqueio ou aluguel já em andamento |
| Pagamento recusado ou falha no gateway |
| Falha no destravamento |

Os nomes das classes de domínio (`Ciclista`, `Bicicleta`, `Aluguel`, `Tarifa`, `FormaPagamento`) vêm do modelo de domínio do TG2. As demais classes (controlador, repositórios e serviços de integração) são classes de projeto, criadas para aplicar os padrões GRASP.

---

## 2. Diagrama de sequência de projeto

```mermaid
classDiagram
    direction LR

    class IniciarAluguelController {
        +iniciarAluguel(ciclistaId, codigoQR) DadosAluguel
    }

    class Ciclista {
        -situacao
        -formasPagamento
        -alugueis
        +verificarPodeAlugar()
        +obterFormaPagamentoPrincipal() FormaPagamento
        +iniciarAluguel(bicicleta, tarifa, autorizacao) Aluguel
    }
    class Bicicleta {
        -codigoQR
        -situacao
        +verificarDisponibilidadePara(ciclista)
        +retirar()
        +marcarSuspeitaDefeito()
    }
    class Aluguel {
        -dataHoraInicio
        -autorizacao
        -situacao
        +Aluguel(ciclista, bicicleta, tarifa, autorizacao)
    }
    class Tarifa {
        -valorDesbloqueio
        -valorPorMinuto
        +valorPreAutorizacao() Dinheiro
    }
    class FormaPagamento {
        -token
        -principal
    }

    class GatewayPagamento {
        <<interface>>
        +preAutorizar(forma, valor) Autorizacao
        +cancelarPreAutorizacao(autorizacao)
    }
    class GatewayPagamentoAdapter
    class ServicoTrava {
        <<interface>>
        +destravar(bicicleta) Confirmacao
    }
    class ServicoTravaAdapter

    class RepositorioCiclista {
        <<interface>>
        +buscarPorId(id) Ciclista
    }
    class RepositorioBicicleta {
        <<interface>>
        +buscarPorCodigoQR(codigo) Bicicleta
        +salvar(bicicleta)
    }
    class RepositorioTarifa {
        <<interface>>
        +obterVigente(dataHora) Tarifa
    }
    class RepositorioAluguel {
        <<interface>>
        +salvar(aluguel)
    }

    IniciarAluguelController ..> RepositorioCiclista
    IniciarAluguelController ..> RepositorioBicicleta
    IniciarAluguelController ..> RepositorioTarifa
    IniciarAluguelController ..> RepositorioAluguel
    IniciarAluguelController ..> GatewayPagamento
    IniciarAluguelController ..> ServicoTrava
    IniciarAluguelController ..> Ciclista
    IniciarAluguelController ..> Bicicleta

    Ciclista "1" o-- "*" Aluguel
    Ciclista "1" o-- "*" FormaPagamento
    Aluguel "*" --> "1" Bicicleta
    Aluguel "*" --> "1" Tarifa
    GatewayPagamento <|.. GatewayPagamentoAdapter
    ServicoTrava <|.. ServicoTravaAdapter
```
---

## 4. Aplicação dos padrões GRASP


| Padrão GRASP | Onde foi aplicado | Responsável |
|---|---|---|
| **Controller** | Coordenação da operação `iniciarAluguel` | `IniciarAluguelController` |
| **Information Expert** | Validar se o ciclista pode alugar; validar disponibilidade; fornecer forma de pagamento; calcular valor de pré-autorização | `Ciclista`, `Bicicleta`, `Tarifa` |
| **Creator** | Criação do `Aluguel` | `Ciclista` |
| **Low Coupling** | Aplicativo e controlador dependem de interfaces, e o domínio não conhece infraestrutura | Controlador, repositórios, interfaces |
| **High Cohesion** | Cada classe com responsabilidades de um só assunto | Todas as classes |
| **Polymorphism** | Variações de gateway de pagamento e de comunicação com a trava | `GatewayPagamento`, `ServicoTrava` |
| **Pure Fabrication** | Repositórios e adaptadores, que não existem no domínio | `Repositorio*`, `*Adapter` |
| **Indirection** | Intermediários entre o sistema e o gateway, a trava e o banco de dados | Interfaces e adaptadores |
| **Protected Variations** | Proteção contra mudança de fornecedor de pagamento, protocolo da trava e regras de tarifa | Interfaces estáveis |


#### Controller

- **Como foi aplicado:** o `IniciarAluguelController` recebe a operação de sistema `iniciarAluguel` vinda do aplicativo e coordena o fluxo: busca os objetos, chama as validações, aciona o pagamento e a trava e persiste o resultado. É um **controlador de caso de uso**, ou seja, trata todos os eventos de sistema de um mesmo caso de uso (UC04).

#### Especialista na Informação

- **Como foi aplicado:**
  - `Ciclista` conhece suas pendências, seu bloqueio, seus aluguéis e suas formas de pagamento. Por isso é ele quem responde `verificarPodeAlugar()` (regras RN01 e RN08) e `obterFormaPagamentoPrincipal()`.
  - `Bicicleta` conhece sua situação e sua reserva. Por isso responde `verificarDisponibilidadePara(ciclista)` (regra RN04) e executa `retirar()`, que muda o próprio estado para "em uso".
  - `Tarifa` conhece os valores. Por isso calcula `valorPreAutorizacao()`, em vez de o controlador buscar valores soltos e fazer contas.


#### Creator

- **Como foi aplicado:** o `Aluguel` é criado pelo `Ciclista` (`iniciarAluguel`), conforme a mensagem `new Aluguel(...)` do diagrama.


#### Baixo Acoplamento

- **Como foi aplicado:**
  - O controlador depende de **interfaces** (`GatewayPagamento`, `ServicoTrava`, repositórios), não de classes concretas.
  - As classes de domínio (`Ciclista`, `Bicicleta`, `Aluguel`, `Tarifa`) não conhecem banco de dados, HTTP, nem o protocolo da trava.
  - `Ciclista` conversa com `Aluguel` e `Bicicleta`, que já são seus colaboradores no modelo de domínio, sem criar novas dependências.


#### Alta Coesão

- **Como foi aplicado:** cada classe tem responsabilidades de um só assunto:
  - `IniciarAluguelController`: coordenar o caso de uso.
  - `Ciclista`: regras sobre o ciclista e seus aluguéis.
  - `Bicicleta`: situação e disponibilidade da bicicleta.
  - `GatewayPagamento`: somente pagamento.

#### Polimorfismo

- **Como foi aplicado:** `GatewayPagamento` e `ServicoTrava` são interfaces com implementações intercambiáveis (por exemplo, `GatewayPagamentoAdapter` para o fornecedor real e uma versão simulada para testes; `ServicoTravaAdapter` para o protocolo escolhido).
- **Por quê:** o comportamento muda conforme o fornecedor ou o ambiente, e o polimorfismo permite que o controlador chame `preAutorizar(...)` ou `destravar(...)` da mesma forma, sem `if` ou `switch` para cada alternativa. Trocar de fornecedor passa a ser criar uma nova implementação, e não modificar o controlador.

#### Fabricação Pura

- **Como foi aplicado:** `IniciarAluguelController`, os repositórios (`RepositorioCiclista`, `RepositorioBicicleta`, `RepositorioTarifa`, `RepositorioAluguel`) e os adaptadores (`GatewayPagamentoAdapter`, `ServicoTravaAdapter`) **não existem no domínio do negócio**; foram inventados para o projeto.


#### Indireção

- **Como foi aplicado:** os repositórios fazem a mediação entre o domínio e o banco de dados, o `GatewayPagamentoAdapter` entre o sistema e o serviço de pagamento e o `ServicoTravaAdapter` entre o sistema e o dispositivo físico da bicicleta.

#### Variações Protegidas

- **Como foi aplicado:** os pontos de instabilidade identificados foram protegidos por interfaces estáveis:

| Ponto de variação | Proteção |
|---|---|
| Fornecedor do gateway de pagamento | Interface `GatewayPagamento` |
| Protocolo de comunicação com a trava (ainda indefinido, ver TG3) | Interface `ServicoTrava` |
| Forma de persistência | Interfaces `Repositorio*` |
| Valores e vigência de tarifas | Objeto `Tarifa` obtido por `RepositorioTarifa.obterVigente` (RN05, RN11) |

