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
sequenceDiagram
    autonumber
    actor U as Ciclista (ator)
    participant App as AppMovel
    participant Ctrl as IniciarAluguelController
    participant RCic as RepositorioCiclista
    participant RBic as RepositorioBicicleta
    participant RTar as RepositorioTarifa
    participant Cic as Ciclista
    participant Bic as Bicicleta
    participant GW as GatewayPagamento
    participant Tr as ServicoTrava
    participant Alu as Aluguel
    participant RAlu as RepositorioAluguel

    U->>App: escaneia QR Code
    App->>Ctrl: iniciarAluguel(ciclistaId, codigoQR)

    Ctrl->>RCic: buscarPorId(ciclistaId)
    RCic-->>Ctrl: ciclista
    Ctrl->>RBic: buscarPorCodigoQR(codigoQR)
    RBic-->>Ctrl: bicicleta

    Ctrl->>Cic: verificarPodeAlugar()
    alt aluguel ativo, pendência ou conta bloqueada (E2, E3)
        Cic-->>Ctrl: AluguelNaoPermitidoException
        Ctrl-->>App: erro com motivo
        App-->>U: exibe motivo e orientação
    else ciclista apto
        Cic-->>Ctrl: ok
        Ctrl->>Bic: verificarDisponibilidadePara(ciclista)
        alt bicicleta indisponível (E1)
            Bic-->>Ctrl: BicicletaIndisponivelException
            Ctrl-->>App: erro e sugestão de outras bicicletas
            App-->>U: exibe bicicletas próximas
        else bicicleta disponível ou reservada para o ciclista
            Bic-->>Ctrl: ok
            Ctrl->>Cic: obterFormaPagamentoPrincipal()
            Cic-->>Ctrl: formaPagamento
            Ctrl->>RTar: obterVigente(dataHora)
            RTar-->>Ctrl: tarifa
            Ctrl->>GW: preAutorizar(formaPagamento, tarifa.valorPreAutorizacao)
            alt recusado ou gateway indisponível (E4, E5)
                GW-->>Ctrl: PagamentoRecusadoException
                Ctrl-->>App: erro de pagamento
                App-->>U: permite trocar o cartão ou tentar de novo
            else pré-autorizado
                GW-->>Ctrl: autorizacao
                Ctrl->>Tr: destravar(bicicleta)
                alt sem confirmação da trava (E6)
                    Tr-->>Ctrl: FalhaDestravamentoException
                    Ctrl->>GW: cancelarPreAutorizacao(autorizacao)
                    Ctrl->>Bic: marcarSuspeitaDefeito()
                    Ctrl-->>App: erro e sugestão de outra bicicleta
                else trava confirmada
                    Tr-->>Ctrl: confirmacao
                    Ctrl->>Cic: iniciarAluguel(bicicleta, tarifa, autorizacao)
                    Cic->>Alu: new Aluguel(ciclista, bicicleta, tarifa, autorizacao)
                    Alu-->>Cic: aluguel
                    Cic->>Bic: retirar()
                    Cic-->>Ctrl: aluguel
                    Ctrl->>RAlu: salvar(aluguel)
                    Ctrl->>RBic: salvar(bicicleta)
                    Ctrl-->>App: DadosAluguel(inicio, tarifa)
                    App-->>U: exibe aluguel em andamento
                end
            end
        end
    end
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
- **Por quê:** a interface do aplicativo não deve conter lógica de negócio nem conhecer as classes do domínio. O controlador é o primeiro objeto fora da interface que recebe a mensagem e delega o trabalho. Além disso, ele não faz o trabalho de negócio, apenas **orquestra**; as regras ficam nos objetos de domínio. Isso mantém o controlador pequeno e evita que ele vire uma classe "faz tudo".
- **Alternativa descartada:** usar um controlador geral para todo o sistema (`SistemaBikeGo`) geraria baixa coesão e uma classe enorme.

#### Especialista na Informação

- **Como foi aplicado:**
  - `Ciclista` conhece suas pendências, seu bloqueio, seus aluguéis e suas formas de pagamento. Por isso é ele quem responde `verificarPodeAlugar()` (regras RN01 e RN08) e `obterFormaPagamentoPrincipal()`.
  - `Bicicleta` conhece sua situação e sua reserva. Por isso responde `verificarDisponibilidadePara(ciclista)` (regra RN04) e executa `retirar()`, que muda o próprio estado para "em uso".
  - `Tarifa` conhece os valores. Por isso calcula `valorPreAutorizacao()`, em vez de o controlador buscar valores soltos e fazer contas.
- **Por quê:** atribuir a responsabilidade a quem tem a informação evita que o controlador acesse os dados internos dos objetos (os chamados getters em excesso), mantém as regras de negócio junto dos dados que elas usam e facilita a manutenção. Se uma regra mudar, por exemplo se for incluído um limite de aluguéis diários, a mudança fica concentrada em `Ciclista`.

#### Creator

- **Como foi aplicado:** o `Aluguel` é criado pelo `Ciclista` (`iniciarAluguel`), conforme a mensagem `new Aluguel(...)` do diagrama.
- **Por quê:** pelo modelo de domínio (TG2), o `Ciclista` agrega e registra seus aluguéis, e possui os dados necessários para inicializar o novo aluguel. Ele também é o objeto que precisa saber se já existe um aluguel ativo (RN01), o que reforça o encaixe. O controlador não precisa saber como um `Aluguel` é construído.

#### Baixo Acoplamento

- **Como foi aplicado:**
  - O controlador depende de **interfaces** (`GatewayPagamento`, `ServicoTrava`, repositórios), não de classes concretas.
  - As classes de domínio (`Ciclista`, `Bicicleta`, `Aluguel`, `Tarifa`) não conhecem banco de dados, HTTP, nem o protocolo da trava.
  - `Ciclista` conversa com `Aluguel` e `Bicicleta`, que já são seus colaboradores no modelo de domínio, sem criar novas dependências.
- **Por quê:** o acoplamento baixo reduz o impacto de mudanças, facilita testes (é possível trocar o gateway por uma versão de teste) e favorece a reutilização. Isso atende diretamente aos critérios de qualidade de manutenibilidade e escalabilidade do TG1 e ao requisito SUP04 do TG3.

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

