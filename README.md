# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG1 – Cenário de Negócio, Concepção e Modelo de Casos de Uso

**Projeto:** BiGo – Aplicativo de aluguel de bicicletas compartilhadas

---

## 1. Cenário de Negócio

### Problema

Em grandes cidades, o deslocamento de curtas e médias distâncias é lento, caro e poluente. Muitas pessoas gostariam de usar bicicleta, mas enfrentam obstáculos: não possuem uma, temem furtos ou só precisam dela em trechos específicos do trajeto.

Os serviços de bicicleta compartilhada existentes costumam apresentar problemas recorrentes: dificuldade de saber onde há bicicletas disponíveis, bicicletas com defeito que continuam listadas, processos de desbloqueio e pagamento confusos e pouca transparência nas tarifas. Isso representa uma **oportunidade** de oferecer um serviço mais confiável, simples e integrado à rotina urbana.

### Razão

- **Mobilidade:** reduz o tempo e o custo em trajetos curtos e complementa o transporte público ("última milha").
- **Sustentabilidade:** substitui viagens de carro e moto, reduzindo emissões e congestionamento.
- **Saúde:** incentiva a atividade física no dia a dia.
- **Negócio:** modelo de receita recorrente (planos e tarifas por uso), com possibilidade de parcerias com prefeituras, empresas e universidades.
- **Tecnologia:** a popularização de smartphones, GPS, QR Code e pagamentos digitais viabiliza um serviço totalmente autoatendido, sem necessidade de atendentes nas estações.

### Descrição

O **BiGo** é um sistema composto por um aplicativo móvel para os ciclistas e um painel web administrativo para a operadora do serviço. Pelo aplicativo, o usuário localiza bicicletas próximas, reserva, desbloqueia via QR Code, pedala e devolve em qualquer estação, com cobrança automática pelo tempo de uso. Pelo painel web, a operadora gerencia estações, frota, tarifas e manutenção, e acompanha indicadores de uso.

**Principais funcionalidades:** cadastro e login; mapa de estações com disponibilidade em tempo real; reserva; desbloqueio por QR Code; cronômetro e cobrança do aluguel; devolução; histórico; reporte de defeitos; gestão de frota e manutenção; relatórios.

### Clientes, usuários e demais envolvidos

| Papel | Quem são | Interesse / Impacto |
|---|---|---|
| **Cliente** | Empresa operadora do serviço | Redução de custos operacionais |
| **Usuário primário** | Ciclistas | Alugar bicicletas de forma rápida e segura |
| **Usuário administrativo** | Operadores/gestores do serviço | Gerir estações, frota, tarifas e relatórios |
| **Usuário de suporte** | Equipe de manutenção | Receber chamados, consertar e liberar bicicletas |
| **Sistemas externos** | Gateway de pagamento, serviço de mapas/GPS, serviço de notificações | Integrações necessárias ao funcionamento |


### Principais critérios de qualidade


| Critério | Justificativa no contexto do BiGo |
|---|---|
| **Usabilidade** | O usuário precisa alugar uma bicicleta em poucos toques, na rua, muitas vezes com pressa e sob sol ou chuva. |
| **Confiabilidade / Disponibilidade** | O sistema deve estar no ar quando o usuário estiver na estação; falhas impedem o uso e geram prejuízo. |
| **Desempenho** | Mapa e desbloqueio devem responder em poucos segundos; a disponibilidade das bicicletas deve ser atualizada em quase tempo real. |
| **Segurança** | Proteção de dados pessoais e de pagamento (LGPD, tokenização de cartão), autenticação segura e prevenção de fraudes e furtos. |
| **Precisão** | Cálculo correto do tempo de uso e do valor cobrado; localização confiável das bicicletas. |
| **Portabilidade / Compatibilidade** | O aplicativo deve funcionar em Android e iOS e em diferentes tamanhos de tela. |
| **Manutenibilidade** | Facilitar a inclusão de novas estações, planos de preço e integrações. |
| **Escalabilidade** | Suportar picos de uso (horários de rush, fins de semana) e crescimento da frota. |

---

## 2 Modelo de Casos de Uso

### Atores

| Ator | Tipo | Descrição |
|---|---|---|
| **Ciclista** | Primário | Pessoa cadastrada que aluga e utiliza as bicicletas. |
| **Operador** | Primário | Funcionário da operadora que administra o serviço pelo painel web. |
| **Gateway de Pagamento** | Secundário (sistema externo) | Processa cobranças e estornos. |

### Casos de uso por ator

**Ciclista**

| Caso de uso |
|---|
|Cadastrar-se e autenticar-se |
|Localizar estações e bicicletas disponíveis |
|Reservar bicicleta |
|Iniciar aluguel (desbloquear bicicleta) |
|Devolver bicicleta e encerrar aluguel |
|Gerenciar formas de pagamento |
|Consultar histórico e recibos |
|Reportar problema na bicicleta |

**Operador**

|Caso de uso |
|---|
|Gerenciar estações e bicicletas |
|Definir planos e tarifas |
|Gerar relatórios |
|Atender solicitações e bloquear usuários |


### Descrição resumida dos casos de uso

|Caso de uso | Descrição resumida |
|---|---|
|Cadastrar-se e autenticar-se | O ciclista cria uma conta com dados pessoais e documento, confirma e-mail/telefone e acessa o app com login e senha. |
|Localizar estações e bicicletas | O ciclista visualiza no mapa as estações próximas, a quantidade de bicicletas e de vagas livres em tempo real. |
|Reservar bicicleta | O ciclista reserva uma bicicleta por tempo limitado para garantir a retirada. |
|Iniciar aluguel | O ciclista escaneia o QR Code da bicicleta; o sistema valida a conta e o pagamento, destranca a bicicleta e inicia a contagem do tempo. |
|Devolver bicicleta | O ciclista trava a bicicleta em uma vaga livre; o sistema confirma a devolução, encerra o aluguel e calcula o valor. |
|Gerenciar formas de pagamento | O ciclista cadastra, edita e remove cartões ou outros meios de pagamento. |
|Consultar histórico e recibos | O ciclista vê aluguéis anteriores, trajetos, tempo, valores e baixa recibos. |
|Reportar problema | O ciclista informa defeito (pneu, freio, trava etc.) ou roubo; a bicicleta é marcada como indisponível e um chamado é aberto. |
|Gerenciar estações e bicicletas | O operador cadastra, edita, ativa e desativa estações e bicicletas. |
|Definir planos e tarifas | O operador cria planos (avulso, diário, mensal) e regras de cobrança, incluindo multas. |
|Acompanhar frota e relatórios | O operador visualiza a localização e o status da frota e emite relatórios de uso e receita. |
|Atender solicitações e bloquear usuários | O operador trata reclamações, estornos e bloqueia contas em caso de fraude ou uso indevido. |
|Consultar chamados de manutenção | O técnico vê a fila de bicicletas com problemas, priorizadas por gravidade e localização. |
|Registrar manutenção e liberar bicicleta | O técnico registra o serviço realizado e devolve a bicicleta ao status "disponível". |

### Caso de uso crítico – Iniciar aluguel

| Campo | Descrição |
|---|---|
| **Nome** | Iniciar aluguel (desbloquear bicicleta) |
| **Ator principal** | Ciclista |
| **Atores secundários** | Gateway de Pagamento |
| **Meta do usuário** | Retirar uma bicicleta e começar a pedalar o mais rápido possível. |
| **Prioridade** | Alta (crítico) |
| **Pré-condições** | 1. O ciclista está autenticado no aplicativo. <br> 2. O ciclista possui forma de pagamento válida cadastrada. <br> 3. O ciclista não possui aluguel em andamento nem pendência financeira. <br> 4. O aplicativo tem acesso à internet e à localização do aparelho. |
| **Gatilho** | O ciclista seleciona "Alugar" e escaneia o QR Code de uma bicicleta (ou usa a reserva feita no UC03). |
| **Pós-condições (sucesso)** | 1. A bicicleta está destravada e vinculada ao ciclista. <br> 2. O aluguel foi registrado com data, hora e estação de origem. <br> 3. A bicicleta consta como "em uso" e a vaga é liberada. <br> 4. A contagem de tempo e o valor parcial estão visíveis no app. |
| **Pós-condições (falha)** | A bicicleta permanece travada e disponível; nenhum aluguel é criado; nenhuma cobrança é efetuada. |

**Fluxo principal**

1. O ciclista abre o aplicativo e seleciona a opção "Alugar".
2. O ciclista escaneia o QR Code da bicicleta.
4. O sistema identifica a bicicleta e verifica que ela está disponível (ou reservada para este ciclista).
5. O sistema verifica a conta do ciclista (sem aluguel em andamento, sem bloqueio ou pendência).
6. O sistema verifica com o Gateway de Pagamento se a forma de pagamento é válida e faz uma **pré-autorização** do valor mínimo.
7. O Gateway de Pagamento confirma a pré-autorização.
8. O sistema envia o comando de destravar à bicicleta.
9. A bicicleta confirma o destravamento.
10. O sistema cria o registro do aluguel (ciclista, bicicleta, estação de origem, data e hora de início) e altera o status da bicicleta para "em uso".
11. O sistema exibe a tela de aluguel em andamento com cronômetro, valor parcial e botão "Reportar problema".
12. O caso de uso termina.

**Fluxos alternativos**

- QR Code ilegível (passo 3):** o ciclista informa manualmente o código numérico impresso na bicicleta e o fluxo retorna ao passo 4.
- Lanterna/câmera indisponível:** o sistema oferece a digitação do código (como em A2).

**Regras de negócio relacionadas**

- Cada ciclista só pode ter um aluguel ativo por vez.
- A pré-autorização de pagamento é liberada ao final do aluguel, quando é feita a cobrança do valor real.
- A reserva expira em 10 minutos; após isso, a bicicleta volta a ficar disponível.

**Requisitos não funcionais**

- O desbloqueio (do escaneamento à confirmação) deve ocorrer em **até 5 segundos** em condições normais de rede.
- Dados de cartão não são armazenados pelo sistema; apenas tokens fornecidos pelo gateway.
- A comunicação entre aplicativo, servidor e bicicleta deve ser criptografada.

### Diagrama de casos de uso (UML)


```mermaid
flowchart LR
    C(["👤 Ciclista"])
    O(["👤 Operador"])
    T(["👤 Técnico de Manutenção"])
    G(["⚙️ Gateway de Pagamento"])

    subgraph BikeGo["Sistema BikeGo"]
        UC01(["UC01 Cadastrar-se e autenticar-se"])
        UC02(["UC02 Localizar estações e bicicletas"])
        UC03(["UC03 Reservar bicicleta"])
        UC04(["UC04 Iniciar aluguel"])
        UC05(["UC05 Devolver bicicleta"])
        UC06(["UC06 Gerenciar formas de pagamento"])
        UC07(["UC07 Consultar histórico e recibos"])
        UC08(["UC08 Reportar problema"])
        UC09(["UC09 Gerenciar estações e bicicletas"])
        UC10(["UC10 Definir planos e tarifas"])
        UC11(["UC11 Acompanhar frota e relatórios"])
        UC12(["UC12 Atender solicitações e bloquear usuários"])
        UC13(["UC13 Consultar chamados de manutenção"])
        UC14(["UC14 Registrar manutenção e liberar bicicleta"])
        VP(["Validar pagamento"])
    end

    C --- UC01 & UC02 & UC03 & UC04 & UC05 & UC06 & UC07 & UC08
    O --- UC09 & UC10 & UC11 & UC12
    T --- UC13 & UC14

    UC04 -. "«include»" .-> UC01
    UC04 -. "«include»" .-> VP
    UC05 -. "«include»" .-> VP
    UC06 -. "«include»" .-> VP
    UC03 -. "«include»" .-> UC02
    UC03 -. "«extend»" .-> UC04
    UC13 -. "«extend»" .-> UC08
    VP --- G
```
