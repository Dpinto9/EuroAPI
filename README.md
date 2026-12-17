# EuroAPI: Stadium Management

REST API and console client to manage football stadiums, with role-based access and data import and export in CSV and XML.

![.NET](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-ASP.NET%20Core-239120)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)

Academic project from 2024. The interface and messages are in Portuguese.

## Features

- Create, read, update and delete stadiums.
- Sign-in with JWT, and routes that need a specific role.
- Import stadiums from CSV or XML, and export them to XML.
- Console client with a menu for every operation.

## Architecture

```mermaid
flowchart LR
    C[ConsolaAppEx<br/>console client] -->|HTTPS + JWT| A[MinhaApi<br/>ASP.NET Core]
    F[CSV and XML files] --> C
    A --> E[Entity Framework Core]
    E --> D[(MySQL)]
```

**Two separate programs.** The client knows only the API's address and never touches the database, so any other client could take its place.

**The role travels in the token.** It is written into the JWT at sign-in, and `[Authorize(Roles = ...)]` checks it on each route without another query.

**An import is all or nothing for invalid lines.** The whole file is read and checked before anything is saved. One invalid line cancels the import and nothing is stored.

## API

| Method | Route | Role | Description |
|---|---|:---:|---|
| `POST` | `/api/Is/login` | | Returns a token |
| `GET` | `/api/Estadios` | | List stadiums |
| `GET` | `/api/Estadios/{id}` | ✓ | One stadium |
| `POST` | `/api/Estadios` | ✓ | Add |
| `PUT` | `/api/Estadios/{id}` | ✓ | Update |
| `DELETE` | `/api/Estadios/{id}` | ✓ | Delete |
| `POST` | `/api/Estadios/importCsv` | ✓ | Import a CSV file |
| `POST` | `/api/Estadios/importXml` | ✓ | Import an XML file |
| `GET` | `/api/Estadios/export` | ✓ | Export to XML |

Routes marked ✓ need the role `Exame25`.

<details>
<summary><strong>File formats</strong></summary>

CSV, with a header line and no commas inside the values:

```csv
nome, capacidade, morada, cidade
Estádio da Luz, 64642, Av. Eusébio da Silva Ferreira, Lisboa
```

XML, the same format used by the export:

```xml
<Estadios>
  <Estadio Id="1">
    <Nome>Estádio da Luz</Nome>
    <Capacidade>64642</Capacidade>
    <Morada>Av. Eusébio da Silva Ferreira</Morada>
    <Cidade>Lisboa</Cidade>
  </Estadio>
</Estadios>
```

</details>

## Getting started

You need the [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) and MySQL 8.

1. Create the database:

   ```sql
   CREATE DATABASE teste1;
   USE teste1;

   CREATE TABLE Contas (
     Id INT NOT NULL PRIMARY KEY,
     Username VARCHAR(45),
     Password VARCHAR(45),
     Role VARCHAR(45)
   );

   CREATE TABLE Estadios (
     Id INT AUTO_INCREMENT PRIMARY KEY,
     Nome VARCHAR(100) NOT NULL,
     Capacidade INT NOT NULL,
     Morada VARCHAR(100) NOT NULL,
     Cidade VARCHAR(50) NOT NULL
   );
   ```

2. Add an account with the role `Exame25`. The console client signs in with the user set in the `Login` method of `ConsolaAppEx/Program.cs`, so use the same values.
3. Set your MySQL password in `MinhaApi/appsettings.json`.
4. Start the API, then the client in another terminal:

   ```bash
   dotnet run --project MinhaApi/MinhaApi.csproj --launch-profile https
   dotnet run --project ConsolaAppEx/ConsolaAppEx.csproj
   ```

The API answers on `https://localhost:7261`.

## Project structure

```
├── MinhaApi/              API: controllers, models and database context
├── ConsolaAppEx/          Console client
└── Arquivos Estádios/     Sample data, including XML, HTML and XSLT versions
```

## What I would change today

- Hash passwords. They are compared as plain text, which is only acceptable in an exercise.
- Keep the signing key and the connection string out of the repository.
- Read CSV with a proper parser, so quoted values can contain commas.
- Ask for the username and password in the client.
