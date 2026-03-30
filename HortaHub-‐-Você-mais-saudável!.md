HortaHub - Sistema de Assinatura de Feira Semanal

O sistema consiste em uma plataforma de assinatura semanal de frutas, legumes e verduras, permitindo que usuários montem sua própria cesta personalizada e recebam os produtos em casa.
O modelo é inspirado em serviços como assinatura recorrente de alimentos frescos, trazendo praticidade e personalização ao usuário.

Permitir que um usuário (assinante):
* Escolha um plano de assinatura
* Monte sua cesta semanal personalizada
* Informe endereço de entrega
* Realize pagamento
* Receba confirmação da assinatura

As interfaces do sistema foram projetadas utilizando o Figma, permitindo a criação de wireframes e protótipos de alta fidelidade.
O uso da ferramenta possibilitou a validação prévia da experiência do usuário (UX) e da interface (UI), garantindo maior clareza no fluxo de navegação e nas interações do sistema.
Os protótipos contemplam todo o fluxo principal de assinatura, incluindo:
* Validação via SMS
* Seleção de plano
* Montagem da cesta
* Inserção de endereço
* Pagamento

Acesso ao Figma: https://www.figma.com/proto/Eul1K6IzIVOcjpgDtrKDrc/ProjetoDePSTelas?node-id=41-175&p=f&t=mDvPh16O0BZ4q1lD-1&scaling=scale-down&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=41%3A175

Video de apresentação das telas: https://youtu.be/3g55zlZEpAc

Parte das interfaces foram implementadas utilizando SwiftUI, framework moderno da Apple Inc. para desenvolvimento de aplicações iOS. Disponível no repositório

## Diagrama de Classes de Domínio
O modelo de domínio do HortaHub estrutura o fluxo de assinatura semanal, vinculando o Assinante a um PlanoAssinatura que define os limites de Produto (Fruta, Legume, Verdura, Grão e Especiaria) para a montagem da Cesta. O Pedido consolida o Endereco, dados de CartaoCredito e o status da operação, culminando na geração do protocolo de confirmação.

A arquitetura utiliza **herança** para organizar as categorias de produtos e planos, além de uma **composição** entre Pedido e Cesta. Essa abordagem garante que a seleção de itens seja tratada como parte exclusiva de cada ciclo de entrega, enquanto a agregação com Produto permite o reuso do catálogo de itens do sistema.

O arquivo para o diagrama (desenvolvido com o software StarUML) está disponível no repositório para melhorr visualização e futuras edições.
<img width="1244" height="396" alt="image" src="https://github.com/user-attachments/assets/c2dec848-000c-42ef-afa8-5cabbf0489eb" />

