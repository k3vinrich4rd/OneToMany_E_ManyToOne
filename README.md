# Categorias e Produtos (OneToMany / ManyToOne)
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Relacionamento `@OneToMany`/`@ManyToOne` entre `CategoriaModel` e `ProdutoModel`
- `ProdutoModelDto` para a entrada da API e `@Query` nos repositórios
- Validações (`@NotBlank`, `@Valid`) nos endpoints

## Stack
- Java 11 · Spring Boot 2.7.3 · Spring Data JPA · PostgreSQL · Lombok · Bean Validation · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `produtos_categorias` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/com/example/categoriaProdutos/model/CategoriaModel.java`](src/main/java/com/example/categoriaProdutos/model/CategoriaModel.java) — lado `@OneToMany`
- [`src/main/java/com/example/categoriaProdutos/model/ProdutoModel.java`](src/main/java/com/example/categoriaProdutos/model/ProdutoModel.java) — lado `@ManyToOne`
- [`src/main/java/com/example/categoriaProdutos/service/ProdutoService.java`](src/main/java/com/example/categoriaProdutos/service/ProdutoService.java) — regras

## O que eu faria diferente hoje
- Cuidar do `fetch` (LAZY) e do N+1, com testes de repositório.
- Usar DTOs com `record` e não expor a entidade JPA direto na API.
