# Futebol API

API REST simples em ASP.NET Core (Minimal APIs) para consulta de times de futebol, com persistência em SQLite via Entity Framework Core.

## Tecnologias

- C# / .NET
- ASP.NET Core Minimal APIs
- Entity Framework Core + SQLite
- Swagger / OpenAPI (documentação interativa dos endpoints)

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/times` | Lista todos os times cadastrados |
| GET | `/times/{id}` | Busca um time pelo id |

## Como rodar

```bash
dotnet restore
dotnet run
```

Com o projeto em execução, a documentação interativa fica disponível em `/swagger`.

## Contexto

Primeiro contato com desenvolvimento de API em C#/.NET — construído para entender o ciclo completo: modelo (`Time`), contexto de dados (`AppDbContext` com EF Core) e exposição via endpoints minimalistas, com Swagger para explorar a API sem precisar de um client externo.
