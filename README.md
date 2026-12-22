# SocializaUNG

**API REST para encontrar ONGs e acompanhar publicações.** Na primeira versão, uma pessoa pode criar uma conta, pesquisar organizações pelo nome, publicar um texto e consultar o próprio histórico.

Java 17 · Spring Boot 3.1 · Spring Security · JWT · MongoDB

## Como uma publicação ganha um autor

O cliente envia o conteúdo da publicação. O serviço [PostCommand](src/main/java/br/com/socializaung/post/PostCommand.java) consulta a identidade autenticada no Spring Security, localiza o usuário pelo e-mail e associa essa conta ao texto antes de gravá-lo. A consulta do mural e a consulta das minhas publicações usam rotas diferentes.

## Rotas para explorar

| Método e caminho | Função |
| --- | --- |
| `POST /v1/auth/signup` | Criar uma conta |
| `POST /v1/auth/login` | Iniciar uma sessão |
| `GET /v1/user/search/ongs?search=educacao` | Procurar uma organização pelo nome |
| `POST /v1/post` | Criar uma publicação |
| `GET /v1/post` | Ler o mural |
| `GET /v1/post/my` | Consultar as publicações da conta atual |
| `GET /v1/notifications` | Consultar notificações |

## Executar localmente

Use um JDK 17 e uma instância de desenvolvimento do MongoDB. Configure `SPRING_DATA_MONGODB_HOST`, `SPRING_DATA_MONGODB_PORT` e `SPRING_DATA_MONGODB_DATABASE`. Para um banco com autenticação, configure também as variáveis de usuário, senha e banco de autenticação do Spring Data MongoDB. Use dados de teste.

```sh
./mvnw spring-boot:run
```

No Windows, use `.\mvnw.cmd spring-boot:run`. Confira a porta no log de inicialização. Para rodar a suíte Maven com a mesma configuração, substitua `spring-boot:run` por `test`.

## Onde começar a leitura

- [Autenticação](src/main/java/br/com/socializaung/core/auth/login/web/AuthenticationRestService.java) recebe cadastro e login.
- [Usuários](src/main/java/br/com/socializaung/core/user/web/UserRestService.java) expõe a busca por organizações.
- [Publicações](src/main/java/br/com/socializaung/post) separa comandos de escrita, consultas e persistência.
- [Notificações](src/main/java/br/com/socializaung/notifications) reúne o modelo, o repositório e a camada HTTP.

Este repositório contém o back-end do MVP. Para experimentar os fluxos, use um cliente HTTP.
