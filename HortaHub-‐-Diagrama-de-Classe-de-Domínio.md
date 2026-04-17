## Diagrama de Classes de Domínio
O modelo de domínio do HortaHub estrutura o fluxo de assinatura semanal, vinculando o Assinante a um PlanoAssinatura que define os limites de Produto (Fruta, Legume, Verdura, Grão e Especiaria) para a montagem da Cesta. O Pedido consolida o Endereco, dados de CartaoCredito e o status da operação, culminando na geração do protocolo de confirmação.

A arquitetura utiliza **herança** para organizar as categorias de produtos e planos, além de uma **composição** entre Pedido e Cesta. Essa abordagem garante que a seleção de itens seja tratada como parte exclusiva de cada ciclo de entrega, enquanto a agregação com Produto permite o reuso do catálogo de itens do sistema.

O arquivo para o diagrama (desenvolvido com o software StarUML) está disponível no repositório para melhor visualização e futuras edições.
<img width="1886" height="653" alt="image" src="https://github.com/user-attachments/assets/f0fb5c39-045e-4e6b-b03e-86e6b5a5abb1" />