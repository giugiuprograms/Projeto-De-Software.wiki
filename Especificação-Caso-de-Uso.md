## Giulia Araki: Realizar Pedido

**Nome do Caso de Uso**: Realizar pedido

**Ator Principal**: Cliente

**Stakeholders e Interesses**:

• Cliente: Quer uma maneira fácil e intuitiva de selecionar itens do menu, especificar detalhes do pedido e enviar o pedido à confeitaria.

• Confeiteiro: Interessado em receber pedidos claros e completos para eficiência na preparação.

**Pré-condições**: Cliente está autenticado e tem acesso ao menu no sistema.

**Pós-condições**: Pedido é registrado no sistema, enviado para a equipe de confeitaria e está pronto para entrega ou retirada.

**Cenário de Sucesso Principal (Fluxo Básico)**:

1. Cliente inicia uma nova sessão de pedido no sistema.
2. Sistema apresenta o menu para o cliente.
3. Cliente navega pelo menu e seleciona itens desejados.
4. Sistema adiciona os itens selecionados ao pedido.
5. Cliente adiciona detalhes específicos para cada item, como quantidade e preferências especiais.
6. Sistema atualiza o pedido com os detalhes fornecidos.
7. Cliente revê o pedido e verifica os itens e os detalhes.
8. Cliente é informado o endereço para retirada.
9. Cliente confirma e envia o pedido.
10. Sistema registra o pedido e gera um recibo com o tempo estimado de preparo.
11. Cliente recebe a confirmação do pedido e o tempo estimado de retirada.

**Fluxos Alternativos**:

• Fluxo Alternativo 1 - Seleção de Item Especial:

    - Condição: Cliente escolhe um item que requer seleções adicionais (como sabor ou cobertura).
    - 3a1. O sistema apresenta as opções disponíveis para o cliente escolher.

• Fluxo Alternativo 2 - Modificação do Pedido:

    - Condição: Cliente deseja modificar o pedido antes da finalização.
    - 7a1. Cliente volta aos itens do menu e faz as alterações desejadas.
    - 7a2. Sistema atualiza o pedido com as alterações.

• Fluxo Alternativo 3 - Pagamento Antecipado:

    - Condição: Pagamento é necessário antes da preparação.
    - 10a1. Cliente é direcionado para a página de pagamento.
    - 10a2. Cliente realiza o pagamento.
    - 10a3. Sistema confirma o pagamento e procede com o pedido.

**Requisitos Especiais**:

• Interface de usuário amigável para seleção e revisão de itens do menu.

• Sistema deve fornecer feedback imediato sobre a disponibilidade dos itens.

• Opções para salvamento de pedidos frequentes para uso futuro.

**Frequência de Ocorrência**: Frequentemente, sempre que um cliente deseja fazer um pedido.

----------------------------------------------------------------------------------------------------------------------------------------------------


## Raphaela Polonis: Gerenciar Fila de Pedidos

![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/e78c5afa-cdec-4f94-a220-6a09b19241e0)
![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/226df3fd-5fac-44aa-8909-9e7ab02dabc2)
**Extensões (ou Fluxos Alternativos):**

- **3a. Estoque insuficiente:** Se o estoque verificado pelo confeiteiro é insuficiente para o preparo do pedido:
  - 3a1. O confeiteiro notifica o sistema sobre a insuficiência.
  - 3a2. O sistema atualiza a fila de pedidos, removendo ou pausando o pedido até que o estoque seja reabastecido.

![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/5b93bfa7-1119-4f78-8087-44edebdd6b06)

------------------------------------------------------------------------------------------------------------------------------------------------------

## Maria Gabriela: Cancelar Pedido

**Nome do Caso de Uso**: Cancelar Pedido
![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/cc27833f-410e-4faa-8c50-7f009e697cf1)

**Regras de Negócio**

RN1: Pedidos só podem ser cancelados se ainda não estiverem em processo de preparo.
RN2: Pedidos pagos online devem ter o reembolso processado imediatamente após o cancelamento.
RN3: Cancelamentos devem ser registrados no sistema com o motivo fornecido pelo cliente.

**Pré-condições**
O pedido foi realizado pelo cliente e registrado no sistema.
O pedido ainda não entrou em processo de preparo.
**Pós-condição**
O pedido é cancelado com sucesso no sistema, e o cliente é notificado sobre o cancelamento.
O reembolso é processado se aplicável.
Pontos de Inclusão

UC007: Processar Reembolso (caso o pagamento tenha sido realizado online).
Pontos de Extensão

![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/61feb634-8d51-4b8e-ac68-d1efc5c9d9f2)
![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/32eb2cea-0e2b-439d-8d9e-a1c4971f9e4a)
![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/9d5519ff-0196-46dc-b953-d67698c67091)
