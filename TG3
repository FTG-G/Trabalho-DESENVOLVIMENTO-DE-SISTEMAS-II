# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG3 – Levantamento e Especificação de Requisitos (Especificação Suplementar)



## Levantamento de Requisitos

O levantamento foi organizado em duas etapas, conforme a orientação de coleta colaborativa:

- **Análise dos artefatos:** leitura do cenário de negócio, critérios de qualidade, dos casos de uso, do modelo de domínio e dos protótipos de tela.
- **Reunião de consolidação:** o grupo reúne as listas, elimina duplicidades, discute divergências e define prioridade e redação final de cada requisito.

### Requisitos derivados dos artefatos

| **Aartefato**            | **Observação**                                                                          |
|----------------------------------|---------------------------------------------------------------------------------------------------------------|
| TG1 – Problema                   | Dificuldade de saber onde há bicicletas disponíveis                                                           |
| TG1 – Problema                   | Bicicletas com defeito continuam listadas                                                                     |
| TG1 – Problema                   | Desbloqueio e pagamento confusos; tarifas pouco transparentes                                                 |
| TG1 – Stakeholders               | Operadora, ciclistas, técnicos, gateway de pagamento, mapas e notificações                                    |
| TG1 – Critérios de qualidade     | Usabilidade, confiabilidade, desempenho, segurança, precisão, portabilidade, manutenibilidade, escalabilidade | 
| TG1 – Casos de uso (UC01 a UC14) | Metas dos atores e fluxos alternativos e de exceção (especialmente UC04)                                      | 
| TG1 – UC04                       | Regras RN01 a RN04 e requisitos não funcionais associados (5 s, tokens, criptografia)                         | 
| TG2 – Modelo de domínio          | Multiplicidades, estados e vigência de tarifas                                                                | 
| TG2 – Protótipos                 | Telas e elementos de interface (QR Code, cronômetro, avaliação, recibo)                                       | 
| TG1 – Qualidade (LGPD)           | Proteção de dados pessoais e de pagamento                                                                     |


## Funcional

### Casos de uso resumidos

| **Caso de uso**                          | **Descrição resumida**                                                                                   | **Ator**                       |
|------------------------------------------|----------------------------------------------------------------------------------------------------------|--------------------------------|
| Cadastrar-se e autenticar-se             | Cria a conta com dados pessoais, confirma e-mail ou telefone e acessa o app.                             | Ciclista                       |
| Localizar estações e bicicletas          | Mostra no mapa as estações próximas e a disponibilidade de bicicletas e vagas em tempo real.             | Ciclista                       |
| Reservar bicicleta                       | Garante uma bicicleta por tempo limitado (10 min).                                                       | Ciclista                       |
| Iniciar aluguel (desbloquear)            | Lê o QR Code, valida conta e pagamento, destrava a bicicleta e inicia a contagem do tempo. Caso crítico. | Ciclista; Gateway de Pagamento |
| Devolver bicicleta                       | Trava a bicicleta em vaga livre, encerra o aluguel e calcula o valor.                                    | Ciclista; Gateway de Pagamento |
| Gerenciar formas de pagamento            | Cadastra, edita e remove cartões.                                                                        | Ciclista; Gateway de Pagamento |
| Consultar histórico e recibos            | Lista aluguéis anteriores e permite baixar recibos.                                                      | Ciclista                       |
| Reportar problema                        | Registra defeito, roubo ou perda; marca a bicicleta como indisponível e abre chamado.                    | Ciclista                       |
| Gerenciar estações e bicicletas          | Cadastra, edita, ativa e desativa estações, vagas e bicicletas.                                          | Operador                       |
| Definir planos e tarifas                 | Cria planos e regras de cobrança, incluindo multas.                                                      | Operador                       |
| Acompanhar frota e relatórios            | Mostra localização e status da frota e emite relatórios de uso e receita.                                | Operador                       |
| Atender solicitações e bloquear usuários | Trata reclamações e estornos; bloqueia contas em caso de fraude ou uso indevido.                         | Operador                       |
| Consultar chamados de manutenção         | Exibe a fila de chamados priorizada por gravidade e localização.                                         | Técnico                        |
| Registrar manutenção e liberar bicicleta | Registra o serviço realizado e devolve a bicicleta ao status disponível.                                 | Técnico                        |

### Requisitos funcionais

|**Requisito**                                                                                                                                                            | **Prioridade** |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| O sistema deve permitir o cadastro de ciclistas com nome, CPF, telefone, e-mail e senha, exigindo aceite dos Termos de Uso e da política de privacidade.                 |Essencial      |
| O sistema deve confirmar o e-mail ou telefone do ciclista por código de verificação antes de liberar o aluguel.                                                          |Essencial      |
| O sistema deve autenticar usuários por e-mail e senha e oferecer recuperação de senha.                                                                                   | Essencial      |
| O sistema deve exibir em mapa as estações próximas, com a quantidade de bicicletas disponíveis e de vagas livres, atualizada em tempo real.                              | Essencial      |
| O sistema deve permitir buscar estações por endereço ou nome e consultar os detalhes de uma estação, incluindo a lista de bicicletas disponíveis.                        | Importante     |
| O sistema deve permitir reservar uma bicicleta por 10 minutos, cancelar a reserva e expirá-la automaticamente ao fim do prazo.                                           | Importante     |
| O sistema deve permitir iniciar o aluguel pela leitura do QR Code da bicicleta, com opção de digitar o código manualmente ou usar uma reserva ativa.                     | Essencial      |
| Antes de destravar, o sistema deve validar a disponibilidade da bicicleta, a inexistência de aluguel ativo, de pendência financeira ou de bloqueio na conta do ciclista. | Essencial      |
| O sistema deve solicitar ao gateway uma pré-autorização do valor mínimo antes de destravar a bicicleta e exibir o resumo de tarifa e pagamento para confirmação.         | Essencial      |
| Durante o aluguel, o sistema deve exibir cronômetro, valor parcial e distância percorrida.                                                                               | Importante     |
| O sistema deve permitir a devolução em vaga livre de uma estação, confirmar o travamento e encerrar o aluguel.                                                           | Essencial      |
| Ao encerrar o aluguel, o sistema deve calcular o valor, efetuar a cobrança, liberar a pré-autorização e gerar o recibo.                                                  | Essencial      |
| O sistema deve permitir que o ciclista avalie a experiência após a devolução.                                                                                            | Desejável      |
| O sistema deve permitir cadastrar, definir como principal, editar e remover formas de pagamento, armazenando apenas tokens do gateway.                                   | Essencial      |
| O sistema deve permitir consultar o histórico de aluguéis, filtrar por período e baixar recibos.                                                                         | Importante     |
|  sistema deve permitir reportar problema (tipo, descrição e foto), marcar a bicicleta como indisponível e abrir chamado de manutenção automaticamente.                  | Essencial      |
| O sistema deve permitir ao operador cadastrar, editar, ativar e desativar estações, vagas e bicicletas.                                                                  | Essencial      |
| O sistema deve permitir ao operador criar planos e tarifas com período de vigência e definir multas.                                                                     | Essencial      |
| O sistema deve exibir ao operador o status e a localização da frota e emitir relatórios de uso e receita por período.                                                    | Importante     |
| O sistema deve permitir ao operador bloquear e desbloquear contas e registrar estornos com motivo.                                                                       | Importante     |
| O sistema deve exibir ao técnico a fila de chamados de manutenção, ordenada por prioridade e localização.                                                                | Importante     |
| O sistema deve permitir ao técnico registrar o serviço realizado e liberar a bicicleta para uso.                                                                         | Essencial      |
| O sistema deve enviar notificações ao ciclista sobre reserva prestes a expirar, aluguel encerrado, cobrança e pendências.                                                | Desejável      |

## Segurança

- Toda utilização do aplicativo e do painel administrativo requer autenticação do usuário.
- Os usuários Operador e Técnico devem alterar a senha de acesso ao sistema a cada 90 dias. Para o Ciclista, a troca não é obrigatória, mas deve ser incentivada. (Proposta)
- O acesso deve ser controlado por perfil: o ciclista acessa apenas os próprios dados; o operador e o técnico acessam apenas as funções do seu perfil.
- O tratamento de dados pessoais deve seguir a LGPD: consentimento explícito, finalidade declarada, possibilidade de consultar, exportar e excluir os dados, e coleta da localização somente com permissão do usuário.
- Ações administrativas (alteração de tarifas, bloqueios, estornos, alteração de frota) devem gerar registro de auditoria com usuário, data e hora.
- O sistema deve ter mecanismos de prevenção a fraudes, como limitar a um aluguel ativo por ciclista e alertar o operador sobre aluguéis com duração anormal.

## Usabilidade

### Fatores Humanos

O ciclista usa o aplicativo na rua, em pé ao lado da bicicleta, sob sol forte ou chuva, muitas vezes com pressa e com uma das mãos ocupada. Dessa forma:

Velocidade, facilidade e processamento isento de erros são de importância primordial no desbloqueio e na devolução, pois o ciclista quer começar e terminar o trajeto rapidamente, senão perceberá de forma negativa a experiência com o serviço.


### Acessibilidade e Documentação

- O aplicativo deve seguir incluindo compatibilidade com leitores de tela e respeito ao tamanho de fonte definido no aparelho.
- O aplicativo e o painel devem estar em português do Brasil.
- Um operador novo deve conseguir executar as tarefas básicas do painel.

## Confiabilidade

### Disponibilidade

- O sistema deve ter disponibilidade mínima ao mês, com atenção especial aos horários de pico (6h às 10h e 17h às 21h). 
- Os dados devem ter backup diário, com perda máxima aceitável de 1 hora e tempo máximo de recuperação de 4 horas .


## Desempenho

Conforme mencionado em fatores humanos, os ciclistas querem começar a pedalar muito rapidamente. Um gargalo em potencial é a pré-autorização externa de pagamento. As metas iniciais, a serem validadas com o cliente, são:

- O mapa deve carregar em até 3 segundos, e mudanças de disponibilidade de bicicletas devem aparecer para o usuário em até 10 segundos.
- O sistema deve suportar 2.000 ciclistas conectados simultaneamente e 100 desbloqueios por minuto no pico, com possibilidade de crescimento.
- Os relatórios do painel devem ser gerados em até 10 segundos para um período de 30 dias.


## Restrições e Interfaces

- Os pagamentos devem ser processados por gateway certificado PCI DSS, de forma que o sistema não trate dados completos de cartão.
- Interfaces externas: gateway de pagamento, serviço de mapas e geolocalização, serviço de notificações e-mail/SMS, e dispositivo de trava das bicicletas (protocolo de comunicação a definir).
- O aplicativo deve atender às políticas de publicação das lojas Google Play e Apple App Store.

## Regras de Negócio

|**Regra de negócio**                                                                                                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cada ciclista só pode ter um aluguel ativo por vez.                                                                                                                                                               |
| A pré-autorização é liberada ao final do aluguel, quando é feita a cobrança do valor real.                                                                                                                        |
| A reserva expira em 10 minutos; após isso, a bicicleta volta a ficar disponível.                                                                                                                                  |
| Bicicletas com situação “em manutenção” ou “bloqueada” não podem ser reservadas nem destravadas.                                                                                                                  |
| O aluguel é cobrado pela tarifa vigente no momento do início.                                                                                                                                                     |
| O valor do aluguel é a soma do valor de desbloqueio com o valor por minuto multiplicado pelos minutos de uso, com a fração de minuto arredondada para cima. Exemplo do protótipo: R$ 3,00 + R$ 0,20 por minuto. |
| A devolução só é válida em vaga livre de estação ativa. Devolução fora de estação gera multa, conforme regra definida pelo operador.                                                                             |
| Ciclista com pendência financeira ou conta bloqueada não pode iniciar aluguel.                                                                                                                                    |
| O relato de defeito marca a bicicleta como indisponível e abre chamado de manutenção; o relato de roubo ou perda bloqueia a bicicleta e notifica o operador.                                                      |
| Uma bicicleta em manutenção só volta a ficar disponível após o registro do serviço pelo técnico.                                                                                                                  |
| Alterações de tarifa não afetam aluguéis em andamento nem já concluídos.                                                                                                                                          |
| O cadastro exige CPF válido e único e e-mail único. A idade mínima para cadastro é de 18 anos.                                                                                                                    |
| Dados de cartão são mantidos somente como token do gateway.                                                                                                                                                       |
| Estornos só podem ser feitos por operador, com registro do motivo.                                                                                                                                                |
| Cada ciclista pode ter no máximo uma reserva ativa por vez.                                                                                                                                                       |
| Aluguel ativo por mais de 24 horas gera alerta ao operador e pode ser tratado como possível perda ou roubo da bicicleta.                                                                                          |
