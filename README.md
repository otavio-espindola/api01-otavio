# API de Gestão de Eventos

API REST para gerenciar eventos, locais e inscrições, desenvolvida como avaliação prática do curso técnico. Inclui relacionamentos JPA, validações, filtros e documentação com Swagger.

## Stack

Java · Spring Boot 3.5 · Spring Data JPA · PostgreSQL · Bean Validation · Springdoc OpenAPI · Maven

## Como rodar

Configure o PostgreSQL em `src/main/resources/application.properties` e execute:

```bash
./mvnw spring-boot:run
```

A API sobe em `http://localhost:8080` e o Swagger em `http://localhost:8080/swagger-ui.html`. A pasta `docs/` reúne os guias usados durante o desenvolvimento.

## Status

Projeto de curso, arquivado para consulta.
