# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG2 – Modelagem de Negócio e Prototipação

---

## 1. Modelo de Domínio

### Diagrama de classes conceitual

```mermaid
classDiagram
    direction LR

    class Usuario {
        <<abstract>>
        nome
        email
        telefone
        senha
        status
    }
    class Ciclista {
        cpf
        dataCadastro
        situacao
    }
    class Operador
    class Tecnico {
        matricula
    }

    class Estacao {
        nome
        endereco
        latitude
        longitude
        capacidade
        situacao
    }
    class Vaga {
        numero
        ocupada
    }
    class ModeloBicicleta {
        nome
        fabricante
        tipo
    }
    class Bicicleta {
        codigoQR
        situacao
    }
    class Reserva {
        dataHoraInicio
        dataHoraExpiracao
        situacao
    }
    class Aluguel {
        dataHoraInicio
        dataHoraFim
        distanciaKm
        valorTotal
        situacao
    }
    class Pagamento {
        valor
        dataHora
        situacao
        tokenTransacao
    }
    class FormaPagamento {
        bandeira
        finalCartao
        tokenGateway
        principal
    }
    class Plano {
        nome
        tipo
        valorBase
    }
    class Tarifa {
        valorDesbloqueio
        valorPorMinuto
        vigenciaInicio
        vigenciaFim
    }
    class Assinatura {
        dataInicio
        dataFim
        situacao
    }
    class ProblemaReportado {
        tipo
        descricao
        dataHora
        foto
    }
    class ChamadoManutencao {
        prioridade
        dataAbertura
        situacao
    }
    class RegistroManutencao {
        servicoRealizado
        dataConclusao
    }
    class Multa {
        motivo
        valor
    }

    Usuario <|-- Ciclista
    Usuario <|-- Operador
    Usuario <|-- Tecnico

    Estacao "1" *-- "1..*" Vaga : possui
    Vaga "0..1" --> "0..1" Bicicleta : abriga
    Bicicleta "*" --> "1" ModeloBicicleta : é do modelo
    Bicicleta "*" --> "0..1" Estacao : está em

    Ciclista "1" --> "*" Reserva : faz
    Reserva "*" --> "1" Bicicleta : reserva
    Ciclista "1" --> "*" Aluguel : realiza
    Aluguel "*" --> "1" Bicicleta : usa
    Aluguel "*" --> "1" Estacao : retirada em
    Aluguel "*" --> "0..1" Estacao : devolução em
    Aluguel "0..1" --> "0..1" Reserva : originado de

    Aluguel "1" --> "*" Pagamento : gera
    Ciclista "1" --> "*" FormaPagamento : cadastra
    Pagamento "*" --> "1" FormaPagamento : usa
    Aluguel "*" --> "0..*" Multa : pode gerar

    Ciclista "1" --> "*" Assinatura : contrata
    Assinatura "*" --> "1" Plano : de
    Plano "1" --> "1..*" Tarifa : define
    Aluguel "*" --> "1" Tarifa : cobrado conforme

    Operador "1" --> "*" Plano : administra
    Ciclista "1" --> "*" ProblemaReportado : reporta
    ProblemaReportado "*" --> "1" Bicicleta : sobre
    ProblemaReportado "1" --> "0..1" ChamadoManutencao : origina
    ChamadoManutencao "*" --> "1" Bicicleta : refere-se a
    Tecnico "1" --> "*" ChamadoManutencao : atende
    ChamadoManutencao "1" --> "0..1" RegistroManutencao : encerrado por
```

### Como a modelagem foi realizada


**1. A partir dos casos de uso (TG1).** Partimos dos 14 casos de uso e analisamos os substantivos presentes nas descrições. Daí surgiram os conceitos, atributos e associações:

| Caso de uso | Conceitos que originou |
|---|---|
| Cadastrar-se | Ciclista, Usuario |
| Localizar estações | Estacao, Vaga, Bicicleta |
| Reservar bicicleta | Reserva |
| Iniciar aluguel | Aluguel, Pagamento, FormaPagamento |
| Devolver bicicleta | Aluguel (estação de devolução), Multa |
| Gerenciar formas de pagamento | FormaPagamento |
| Reportar problema | ProblemaReportado, ChamadoManutencao |
| Estações, planos e tarifas | Estacao, Plano, Tarifa |
| Manutenção | Tecnico, RegistroManutencao |


---

### 2. Navegabilidade

```mermaid
flowchart TD
    A[01 Login] -->|Criar conta| B[02 Cadastro]
    B -->|Cadastrar| C
    A -->|Entrar| C[03 Mapa de estações]

    C -->|Selecionar estação| D[04 Detalhe da estação]
    C -->|Escanear QR e alugar| E[05 Escanear QR]
    D -->|Reservar / Alugar agora| E
    E -->|QR lido| F[06 Confirmar aluguel]
    F -->|Destravar bicicleta| G[07 Aluguel em andamento]
    G -->|Reportar problema| J[10 Reportar problema]
    G -->|Devolver bicicleta| H[08 Devolução concluída]
    J --> G
    H -->|Concluir| C

    C -->|Aba Histórico| I[09 Histórico]
    C -->|Aba Perfil| K[11 Formas de pagamento]
    F -->|Trocar pagamento| K
    I -->|Voltar| C
    K -->|Voltar| C
```
