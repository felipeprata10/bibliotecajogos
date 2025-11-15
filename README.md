Biblioteca de Jogos

Este é um projeto de exemplo de uma Biblioteca de Jogos desenvolvida com Spring Boot e Thymeleaf. A aplicação permite gerenciar uma coleção de jogos, incluindo operações de criação, leitura, atualização e exclusão (CRUD) de jogos e suas categorias.

Como Compilar e Executar

Para compilar e executar esta aplicação, siga os passos abaixo:

1.  Pré-requisitos:
    Java Development Kit (JDK) 21 ou superior
    Maven 3.6.x ou superior

2.  Compile o projeto:
    ./mvnw clean install

3.  Execute a aplicação:
    ./mvnw spring-boot:run

4.  Acesse a aplicação:
    Após a execução, a aplicação estará disponível em `http://localhost:8080`.
    O console H2 estará disponível em `http://localhost:8080/h2-console` (com as credenciais `sa` e senha vazia).
