**Giulia Araki: Realizar Pedido**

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


**Raphaela Polonis: Gerenciar Fila de Pedidos**

![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314410/809f2f6b-1872-4703-b5f6-8b1fb099fb0a)
![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314410/5c230326-aef2-4c74-907f-591b7efbfeec)
Extensões (ou Fluxos Alternativos):

Nenhuma extensão necessária pois o sistema previamente valida o estoque antes de adicionar pedidos à fila de preparo.

![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314410/f38eaeb8-bd1b-4f7d-9880-cdaae4a1be8a)

------------------------------------------------------------------------------------------------------------------------------------------------------

**Maria Gabriela: Avaliar Pedido**

**Nome do Caso de Uso**: avaliar Pedido
![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/fa42b9e2-bd8c-46a5-928b-b253f5e41e34)


**Regras de Negócio**
RN1: Pedidos só podem ser aceitos se a confeiteira tiver os recursos e habilidades necessárias para executar o pedido dentro dos padrões de qualidade da confeitaria.
RN2: A avaliação do pedido deve ser concluída dentro de um prazo de 24 horas após o recebimento do pedido.

**Pré-condições**

Pedido foi realizado pelo cliente e enviado ao sistema.

**Pós-condição**
O pedido é classificado como 'viável' ou 'inviável' com uma explicação detalhada caso seja inviável.
Pontos de Inclusão

UC002: Aceitar ou Não Pedido (caso o pedido seja considerado viável).
Pontos de Extensão

UC003: Notificar Cliente em caso de rejeição do pedido.

![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/af73adeb-efb4-4f5a-b9dd-4f2312e14d22)
![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/91eb01ea-f246-48d5-8655-18fcb4c56922)
![image](https://github.com/giugiuprograms/Projeto-De-Software/assets/163314094/ba5ada71-5327-4455-bd5d-2464beaa965d)
