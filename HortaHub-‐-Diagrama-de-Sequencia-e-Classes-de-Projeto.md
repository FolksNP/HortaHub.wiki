# Diagrama de sequencia do projeto de assinatura:

A modelagem proposta para o sistema "Frutas em Casa (HortHub)" estrutura o fluxo de assinatura e montagem de cestas semanais de hortifruti. O processo inicia com a autenticação do assinante via SMS e a seleção de um plano de assinatura, que define os limites de quantidade para cada categoria de produto. A dinâmica principal consiste na personalização da cesta pelo usuário, que escolhe itens entre frutas, legumes e verduras, respeitando as regras do plano escolhido e as disponibilidades do catálogo atualizado.  

* O fechamento da operação ocorre em etapas integradas:

* Gestão do Pedido: Após a escolha dos produtos, o sistema consolida a cesta e vincula o endereço de entrega fornecido pelo assinante.  

* Fluxo de Status: A compra assume inicialmente o status de "aguardando aprovação" até que a transação financeira seja processada.  

* Pagamento e Validação: O assinante fornece os dados do cartão de crédito, o sistema valida o pagamento junto à operadora e, após a confirmação, atualiza a assinatura para o status "aprovado".  

* Finalização: O ciclo se encerra com a geração de um número de protocolo e a exibição das informações de entrega para o cliente.

## Diagrama:

<img width="4048" height="6630" alt="Sequencia-2" src="https://github.com/user-attachments/assets/6373544d-a482-4197-bc70-b3c537371841" />


# Diagrama de Classes de Projeto

<img width="1719" height="595" alt="image" src="https://github.com/user-attachments/assets/e49dfbfd-96cd-4523-b50c-26893767bcb3" />

O sistema "Frutas em Casa (HortHub)" é estruturado para gerir assinaturas de cabazes hortícolas, conectando o Assinante a um PlanoAssinatura através de um Contrato formal. Cada plano define o custo semanal e utiliza a classe LimiteCategoria para controlar a quantidade de produtos permitida em cada categoria, como frutas ou legumes.

A operação logística baseia-se na criação de um Pedido, que gera uma Cesta composta por diversos itens. Cada ItemCesta refere-se a um Produto específico, que armazena informações de preço, unidade de medida e safra, sendo devidamente classificado pela CategoriaProduto.

No âmbito financeiro, o sistema processa o Pagamento vinculando o valor total ao CartãoCredito do cliente. A transação é validada por uma OperadoraCartao, garantindo que o fluxo de cobrança esteja em conformidade com o plano submetido.

Por fim, a modelagem foca na organização de endereços e histórico de pedidos, permitindo que o assinante receba suas entregas em diferentes locais cadastrados. Essa estrutura em classes facilita a manutenção do código e a escalabilidade do projeto ao longo do tempo.