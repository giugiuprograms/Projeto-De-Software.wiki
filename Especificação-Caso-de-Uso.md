**Giulia Araki: Realizar Pedido**

Nome do Caso de Uso: Realizar pedido

Ator Principal: Cliente

Stakeholders e Interesses:

•	Cliente: Quer uma maneira fácil e intuitiva de selecionar itens do menu, especificar detalhes do pedido e enviar o pedido à confeitaria.
•	Confeiteiro: Interessado em receber pedidos claros e completos para eficiência na preparação.
Pré-condições: Cliente está autenticado e tem acesso ao menu no sistema.

Pós-condições: Pedido é registrado no sistema e enviado para a equipe de confeitaria.

Cenário de Sucesso Principal (Fluxo Básico):

1.	Cliente inicia uma nova sessão de pedido no sistema.
2.	Cliente navega pelo menu e seleciona itens desejados.
3.	Cliente adiciona detalhes específicos para cada item, como quantidade e preferências especiais.
4.	Cliente revê o pedido e verifica os itens e os detalhes.
5.	Cliente fornece informações de entrega ou opta pela retirada no local.
6.	Cliente confirma e envia o pedido.
7.	Sistema registra o pedido e gera um recibo com o tempo estimado de preparo.
8.	Cliente recebe a confirmação do pedido e o tempo estimado de entrega ou retirada.
Extensões (ou Fluxos Alternativos):

•	3a. Se o cliente escolher um item que requer seleções adicionais (como sabor ou cobertura):
•	3a1. O sistema apresenta as opções disponíveis para o cliente escolher.
•	4a. Se o cliente desejar modificar o pedido antes da finalização:
•	4a1. Cliente volta aos itens do menu e faz as alterações desejadas.
•	6a. Se o pagamento for necessário antes da preparação:
•	6a1. Cliente é direcionado para a página de pagamento.
•	6a2. Cliente realiza o pagamento.
•	6a3. Sistema confirma o pagamento e procede com o pedido.
Requisitos Especiais:

•	Interface de usuário amigável para seleção e revisão de itens do menu.
•	Sistema deve fornecer feedback imediato sobre a disponibilidade dos itens.
•	Opções para salvamento de pedidos frequentes para uso futuro.
Frequência de Ocorrência: Frequentemente, sempre que um cliente deseja fazer um pedido.


**Raphaela Polonis: Preparar Pedido**

Nome do Caso de Uso: Preparar pedido

Ator Principal: Confeiteiro

Stakeholders e Interesses:

•	Confeiteiro: Quer uma interface clara para saber quais pedidos precisam ser preparados, instruções detalhadas para a preparação e um meio eficiente de notificar a conclusão.
•	Cliente: Deseja que o pedido seja preparado corretamente e no tempo prometido.
Pré-condições: Pedido confirmado e aceito no sistema.

Pós-condições: Pedido preparado e pronto para ser entregue ou para retirada pelo cliente.

Cenário de Sucesso Principal (Fluxo Básico):

1.	O sistema notifica o confeiteiro de um novo pedido.
2.	O confeiteiro consulta os detalhes do pedido.
3.	O confeiteiro reúne os ingredientes necessários.
4.	O confeiteiro segue as instruções de preparo.
5.	O pedido é finalizado.
6.	O confeiteiro marca o pedido como “pronto” no sistema.
Extensões (ou Fluxos Alternativos):

•	2a. Se os ingredientes necessários estão em falta:
•	2a1. O confeiteiro notifica a necessidade de reposição.
•	2a2. O pedido é pausado até que os ingredientes estejam disponíveis.
•	4a. Se ocorrer um erro no preparo:
•	4a1. O confeiteiro começa novamente o preparo do item afetado.
Requisitos Especiais:

•	O sistema deve atualizar em tempo real a lista de pedidos a serem preparados.
•	O sistema deve fornecer opções para que o confeiteiro notifique problemas durante o preparo.
Frequência de Ocorrência: Pode acontecer a qualquer momento durante o horário de funcionamento da confeitaria.



**Maria Gabriela: Realizar Pagamento**

Nome do Caso de Uso: Realizar pagamento

Ator Principal: Cliente

Stakeholders e Interesses:

•	Cliente: Deseja um processo de pagamento seguro, rápido e confiável.
•	Confeitaria: Quer receber pagamentos de forma eficiente e rastrear todas as transações.
Pré-condições: Pedido foi realizado e confirmado no sistema.

Pós-condições: O pagamento é processado com sucesso, e o sistema atualiza o status do pedido para “Pago”.

Cenário de Sucesso Principal (Fluxo Básico):

1.	Cliente escolhe a opção de realizar o pagamento após a confirmação do pedido.
2.	Cliente é apresentado com opções de pagamento (cartão de crédito, débito, pagamento online, etc.).
3.	Cliente seleciona o método de pagamento preferido.
4.	Cliente fornece as informações necessárias para o pagamento.
5.	Sistema valida as informações e processa o pagamento.
6.	Cliente recebe a confirmação do pagamento bem-sucedido.
7.	Sistema atualiza o status do pedido e gera um recibo digital.
Extensões (ou Fluxos Alternativos):

•	5a. Se o pagamento não for autorizado:
•	5a1. Cliente é notificado da falha no pagamento.
•	5a2. Cliente é solicitado a tentar novamente ou usar um método de pagamento alternativo.
•	7a. Se o cliente solicitar um recibo físico:
•	7a1. Sistema oferece a opção de imprimir um recibo no local ou envia por correio, conforme a escolha do cliente.
Requisitos Especiais:

•	Conexão segura de internet para proteger as informações do cliente.
•	Sistema deve oferecer múltiplas formas de pagamento.
•	Suporte para a geração de recibos digitais e físicos.
Frequência de Ocorrência: Cada vez que um cliente conclui um pedido e opta por pagar através do sistema.