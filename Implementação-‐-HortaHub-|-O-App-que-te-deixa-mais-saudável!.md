O HortaHub foi todo estruturado com Java e Spring Boot, usando PostgreSQL como banco de dados. A escolha dessa stack foi estratégica: precisávamos de um ambiente que aguentasse o tranco de gerenciar assinaturas e contratos com consistência total de dados.

O ponto chave aqui é que a implementação não fugiu do que foi planejado. A gente seguiu de forma fiel as classes que foram definidas lá na modelagem, garantindo que o que tá no código é exatamente o que foi desenhado no diagrama.

Pra organização, dividimos tudo no padrão de camadas: Controller, Service e Repository. Com o Spring Data JPA, mapeamos as entidades direto pro banco, mantendo as associações de planos e contratos bem amarradas. Por fim, o sistema ficou limpo, fácil de manter e pronto pra escalar conforme a demanda de entregas for crescendo.

Video no YouTube: https://youtu.be/5JtbwASo4Hk
