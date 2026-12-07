# Azure Key Vault and Azure SQL API

An ASP.NET Core minimal API (.NET 6) that reads its SQL Server connection string from Azure Key Vault at startup and exposes data from the AdventureWorks 2019 sample database through Entity Framework Core. It was an exercise in keeping secrets out of configuration and deploying to Azure App Service with GitHub Actions.

## How it works

- `appsettings.json` holds only the Key Vault URI (`VaultKey`).
- At startup, `SecretClient` with `DefaultAzureCredential` reads the secret named `autodemon`, which contains the connection string, and passes it to `AdventureWorks2019Context`.
- The EF Core model in `Data/` and `Models/` was scaffolded from AdventureWorks 2019 (HumanResources, Person and Purchasing tables).
- Endpoint: `GET /api/person` returns all rows from `Person.Person`. Swagger UI is enabled.
- `.github/workflows/master_autoapitester.yml` builds the project and deploys it to an Azure Web App on pushes to `master`.

## Running it

Requirements: .NET 6 SDK, an Azure Key Vault containing a secret `autodemon` with a SQL Server connection string to an AdventureWorks 2019 database, and an identity that can read it (for example `az login` locally).

1. Set `VaultKey` in `appsettings.json` to your Key Vault URI.
2. Run:

   ```bash
   dotnet run
   ```

3. Open `/swagger` and call `GET /api/person`.
