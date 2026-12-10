# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG6 - Descrição da arquitetura do sistema


## Diagrama de pacotes

.
```mermaid
flowchart LR
    subgraph Apresentacao["«package» Apresentação"]
        App["Aplicativo do ciclista"]
        Painel["Painel web da operadora"]
        API["API e adaptadores de entrada"]
        App -->|"solicita operações"| API
        Painel -->|"solicita operações"| API
    end

    subgraph Aplicacao["«package» Aplicação"]
        CasosUso["Casos de uso e controladores<br/>Aluguel, reserva, frota, tarifas,<br/>manutenção e relatórios"]
        Portas["Portas de saída<br/>Repositórios, pagamento,<br/>travas, notificações e geolocalização"]
    end

    subgraph Dominio["«package» Domínio"]
        Entidades["Entidades<br/>Ciclista, Bicicleta, Estação,<br/>Reserva, Aluguel, Tarifa"]
        Regras["Regras de negócio<br/>Disponibilidade, cobrança,<br/>elegibilidade e manutenção"]
        Entidades --> Regras
    end

    subgraph Infraestrutura["«package» Infraestrutura"]
        Persistencia["Adaptadores de persistência"]
        Pagamento["Adaptador do gateway de pagamento"]
        Trava["Adaptador das travas"]
        Comunicacao["Adaptadores de notificações e geolocalização"]
    end

    subgraph Externos["«package» Sistemas externos"]
        BD[("Banco de dados")]
        Gateway["Gateway de pagamento"]
        Travas["Travas eletrônicas"]
        Mensageria["Serviço de e-mail / SMS"]
        Mapas["Serviço de mapas / geolocalização"]
    end

    API -->|"invoca casos de uso"| CasosUso
    CasosUso -->|"aplica regras e modelos"| Regras
    CasosUso -->|"depende dos contratos"| Portas

    Persistencia -->|"implementa repositórios"| Portas
    Pagamento -->|"implementa porta de pagamento"| Portas
    Trava -->|"implementa porta de travas"| Portas
    Comunicacao -->|"implementa portas de comunicação"| Portas
    Persistencia -->|"mapeia entidades"| Entidades

    Persistencia --> BD
    Pagamento --> Gateway
    Trava --> Travas
    Comunicacao --> Mensageria
    Comunicacao --> Mapas
```

## 3. Responsabilidade das camadas

| Pacote/camada | Responsabilidade | Exemplos do BiGo |
|---|---|---|
| **Apresentação** | Receber ações de ciclistas e da equipe da operadora e apresentar resultados. Os adaptadores de entrada convertem as solicitações para as operações da aplicação. | Aplicativo, painel web e API/adaptadores de entrada. |
| **Aplicação** | Coordenar os casos de uso e declarar os contratos necessários para persistência e integrações. Não contém detalhes de fornecedores ou protocolos. | Iniciar e encerrar aluguel, reservar bicicleta, gerir frota e tarifas, registrar manutenção e gerar relatórios; portas de repositórios, pagamento e trava. |
| **Domínio** | Conter conceitos e regras de negócio que devem permanecer independentes de interface, banco de dados e fornecedores. | Ciclista, Bicicleta, Estação, Reserva, Aluguel, Tarifa e regras de elegibilidade, disponibilidade e cobrança. |
| **Infraestrutura** | Implementar os contratos definidos para fora do núcleo e traduzir chamadas para tecnologias ou serviços externos. | Repositórios concretos, adaptador do gateway, comunicação com travas, serviço de notificações e integração geográfica. |
| **Sistemas externos** | Oferecer recursos que o BiGo consome, sem pertencer ao domínio do sistema. | Banco de dados, gateway de pagamento, travas, e-mail/SMS e serviço de mapas/geolocalização. |

## 4. Motivo das dependências

| Dependência | Motivo |
|---|---|
| Aplicativo e painel → API/adaptadores de entrada | Os dois canais precisam enviar ações ao BiGo e receber resultados por uma fronteira controlada, sem acessar diretamente o domínio ou o banco de dados. |
| API/adaptadores de entrada → casos de uso | A camada de apresentação delega as operações aos fluxos da aplicação, como iniciar aluguel, administrar estações e consultar relatórios. |
| Casos de uso → domínio | Os casos de uso aplicam as regras e manipulam os conceitos do negócio, por exemplo validar disponibilidade e calcular a cobrança conforme a tarifa vigente. |
| Casos de uso → portas de saída | Os fluxos precisam persistir dados e solicitar pagamentos, destravamentos e notificações, mas dependem de contratos estáveis, não de fornecedores concretos. |
| Adaptadores de infraestrutura → portas de saída | Cada adaptador implementa o contrato requerido pela aplicação. Assim, a integração ou tecnologia pode ser trocada sem introduzir dependência do núcleo para a infraestrutura. |
| Adaptadores de persistência → domínio | A persistência precisa converter e armazenar os conceitos do negócio, sem fazer as entidades conhecerem banco de dados ou detalhes de armazenamento. |
| Adaptadores de persistência → banco de dados | O banco armazena contas, frota, reservas, aluguéis, tarifas e demais dados necessários entre operações. |
| Adaptador de pagamento → gateway | A pré-autorização e a cobrança são processadas pelo gateway; os detalhes do fornecedor ficam isolados no adaptador e o BiGo conserva somente os tokens previstos nos requisitos. |
| Adaptador das travas → travas eletrônicas | Os comandos de destravamento e travamento precisam ser convertidos para o protocolo do dispositivo, que ainda será definido. |
| Adaptador de comunicação → e-mail/SMS | Os avisos de reserva, encerramento, cobrança e pendência dependem de um serviço externo, que pode variar conforme a operadora. |
| Adaptador de comunicação → mapas/geolocalização | A localização e a consulta de serviços geográficos podem ser fornecidas por terceiros; essa dependência fica fora das regras de aluguel e frota. |

