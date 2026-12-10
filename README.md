# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG5 – Diagrama de Componentes

## 1. Objetivo e escopo

Este artefato apresenta uma visão lógica e de alto nível do BiGo, sistema de aluguel de bicicletas compartilhadas descrito nas TG1 a TG4. Os componentes representam responsabilidades do sistema e suas dependências; não definem tecnologias, protocolos ou uma arquitetura física já implementada.

O diagrama reúne os canais usados por ciclistas e pela equipe da operadora, os módulos de negócio identificados nos requisitos e as integrações externas necessárias ao serviço.

## 2. Diagrama de componentes

```mermaid
flowchart LR
    Ciclista["Aplicativo do ciclista"]
    Painel["Painel web da operadora"]
    Mapas["Serviço externo de mapas e geolocalização"]
    Gateway["Gateway externo de pagamento"]
    Travas["Travas eletrônicas das bicicletas"]
    Mensageria["Serviço externo de e-mail / SMS"]

    subgraph BiGo["Sistema BiGo"]
        API["API de aplicação"]
        Acesso["Autenticação e perfis"]
        Aluguel["Aluguéis e reservas"]
        Frota["Frota, estações e manutenção"]
        Tarifas["Planos e tarifas"]
        Pagamentos["Integração de pagamentos"]
        TravaAdapter["Integração com travas"]
        Notificacoes["Notificações"]
        Relatorios["Relatórios"]
        Persistencia["Persistência e repositórios"]
        BD[("Banco de dados")]
    end

    Ciclista -->|"consultas e operações do ciclista"| API
    Painel -->|"gestão da operação e manutenção"| API
    Ciclista -->|"mapa e localização do dispositivo"| Mapas

    API -->|"autentica e autoriza"| Acesso
    API -->|"encaminha casos de uso"| Aluguel
    API -->|"consulta e administra frota"| Frota
    API -->|"administra planos e tarifas"| Tarifas
    API -->|"consulta indicadores"| Relatorios

    Aluguel -->|"verifica e atualiza bicicleta / estação"| Frota
    Aluguel -->|"obtém tarifa vigente"| Tarifas
    Aluguel -->|"pré-autoriza e cobra"| Pagamentos
    Aluguel -->|"solicita destravamento"| TravaAdapter
    Aluguel -->|"eventos de reserva e aluguel"| Notificacoes
    Pagamentos -->|"solicita operações financeiras"| Gateway
    TravaAdapter -->|"comandos e confirmação"| Travas
    Notificacoes -->|"envia mensagens"| Mensageria

    Acesso --> Persistencia
    Aluguel --> Persistencia
    Frota --> Persistencia
    Tarifas --> Persistencia
    Relatorios -->|"consulta dados operacionais"| Persistencia
    Persistencia -->|"lê e grava"| BD
```

## 3. Motivo das conexões

| Conexão | Motivo |
|---|---|
| Aplicativo do ciclista → API de aplicação | O aplicativo precisa acessar as funções de cadastro, consulta de estações, reserva, aluguel, devolução, histórico e reporte de problemas. |
| Painel web da operadora → API de aplicação | O painel usa as funções administrativas para gerenciar frota, estações, planos, tarifas, chamados e relatórios. |
| Aplicativo do ciclista → Serviço de mapas e geolocalização | O mapa apresenta estações próximas e usa a localização do dispositivo para apoiar a busca. A integração exata (no aplicativo ou por serviço intermediário) depende da tecnologia escolhida. |
| API de aplicação → Autenticação e perfis | As operações precisam identificar quem está usando o sistema e aplicar permissões de ciclista, operador ou técnico. |
| API de aplicação → Aluguéis e reservas | Encaminha as operações centrais de reservar, iniciar e encerrar aluguel, além de reportar problemas. |
| API de aplicação → Frota, estações e manutenção | Fornece consultas e operações administrativas sobre bicicletas, estações, vagas e manutenção. |
| API de aplicação → Planos e tarifas | Permite ao operador administrar planos e regras de cobrança, e aos casos de uso obter tarifas. |
| API de aplicação → Relatórios | Atende às consultas de indicadores de uso e receita solicitadas pelo painel. |
| Aluguéis e reservas → Frota, estações e manutenção | Antes de iniciar um aluguel, é preciso validar a disponibilidade da bicicleta; ao iniciar, devolver ou reportar defeito, o estado da bicicleta e da vaga deve ser atualizado. |
| Aluguéis e reservas → Planos e tarifas | O aluguel precisa obter a tarifa vigente no início para calcular a pré-autorização e manter a cobrança consistente. |
| Aluguéis e reservas → Integração de pagamentos | O fluxo valida o pagamento, solicita pré-autorização antes do desbloqueio e realiza a cobrança ao encerrar o aluguel. |
| Aluguéis e reservas → Integração com travas | O caso de uso de iniciar aluguel envia o comando para destravar a bicicleta e depende da confirmação do dispositivo. |
| Aluguéis e reservas → Notificações | Reserva prestes a expirar, aluguel encerrado, cobrança e pendências podem gerar avisos ao ciclista. |
| Integração de pagamentos → Gateway externo de pagamento | O gateway processa pré-autorizações, cobranças e liberações; o BiGo mantém apenas os tokens, sem armazenar dados completos do cartão. |
| Integração com travas → Travas eletrônicas | A integração traduz os comandos do sistema para o protocolo do dispositivo e devolve a confirmação de travamento ou destravamento. |
| Notificações → Serviço externo de e-mail / SMS | O envio de mensagens depende do serviço de comunicação escolhido pela operadora. |
| Autenticação, aluguéis, frota, tarifas e relatórios → Persistência e repositórios | Esses módulos precisam consultar ou registrar contas, operações, estados da frota, regras de tarifa e dados para relatórios. O componente isola o negócio dos detalhes de armazenamento. |
| Persistência e repositórios → Banco de dados | O banco mantém os dados necessários entre as operações do sistema; os módulos acessam-no por meio da persistência, em vez de depender diretamente da tecnologia do banco. |

## 4. Relação com os artefatos anteriores

- **TG1:** os canais e módulos atendem aos atores ciclista, operador e técnico, bem como às integrações externas identificadas.
- **TG2:** os módulos de frota, aluguel, tarifas, pagamento e manutenção agrupam responsabilidades relacionadas às entidades do modelo de domínio.
- **TG3:** as integrações externas refletem as interfaces de pagamento, mapas/geolocalização, notificações e travas; os requisitos de segurança justificam a separação da autenticação e dos perfis.
- **TG4:** os componentes de aluguéis, persistência, pagamento e trava refletem as responsabilidades e interfaces usadas no caso crítico de iniciar aluguel.

