# MVC Project (Employees & Departments)

An ASP.NET Core MVC web application for managing employees and departments, built as a learning project with a layered architecture.

## Tech stack
- C# / .NET 5 (ASP.NET Core MVC, Razor views)
- Entity Framework Core 5 with SQL Server (code-first, migrations)
- AutoMapper
- Repository + Unit of Work patterns

## Solution structure
```
Demo.PL Solution.sln
├── Demo.PL    # Presentation layer: MVC controllers (Department, Employee, Home), Razor views, ViewModels, helpers, Startup/Program
├── Demo.BLL   # Business logic layer: repository interfaces, repositories, UnitOfWork
└── Demo.DAL   # Data access layer: models (Department, Employee), AppDbContext, configurations, migrations
```
Dependencies: `Demo.PL` -> `Demo.BLL` -> `Demo.DAL`.

## Getting started
Prerequisites: .NET 5 SDK, SQL Server (or LocalDB), Visual Studio 2019/2022 or the `dotnet` CLI.

1. Clone the repo.
2. Check the connection string in `Demo.PL/appsettings.json` (default: local SQL Server, database `MvcApplicationAprile`, Windows authentication).
3. Apply the migrations:
   ```
   dotnet ef database update --project Demo.DAL --startup-project Demo.PL
   ```
4. Run:
   ```
   dotnet run --project Demo.PL
   ```

## Status
Work in progress. More features will be added.
