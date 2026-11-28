# BookListMVC

BookListMVC is a small ASP.NET Core MVC application for displaying book records. The current implementation has a `Book` model with name, author, and ISBN fields, an EF Core context, a SQL Server provider, and a Books index page.

## Features

- Displays book records from the database.
- Uses Entity Framework Core with a SQL Server database.
- Includes an EF Core migration for the Books table.

The current controller exposes a list page; create, edit, and delete workflows are not present.

## Technology and prerequisites

- .NET Core 3.1 SDK
- SQL Server
- EF Core CLI tool (`dotnet-ef`) to apply the included migration
- Git

The project targets `netcoreapp3.1` and references Entity Framework Core 5.

## Configure and run

From the repository root, configure the `ConnectionStrings:DefaultConnection` setting for your local SQL Server. For example, set it as an environment variable in your shell, then restore packages, apply the migration, and run the app:

```bash
export ConnectionStrings__DefaultConnection="<your-local-sql-server-connection-string>"
dotnet restore BookListMVC.sln
dotnet ef database update --project BookListMVC/BookListMVC.csproj --startup-project BookListMVC/BookListMVC.csproj
dotnet run --project BookListMVC/BookListMVC.csproj
```

In PowerShell, set the environment variable with:

```powershell
$env:ConnectionStrings__DefaultConnection = "<your-local-sql-server-connection-string>"
```

Keep real database credentials out of committed files.

## Project structure

- `BookListMVC/Controllers/BooksController.cs` — book-list action
- `BookListMVC/Models/Book.cs` — book entity
- `BookListMVC/Models/ApplicationDbContext.cs` — EF Core context
- `BookListMVC/Migrations` — database migration history
- `BookListMVC/Views/Books` — book-list view

## Testing

No automated test project is included in the repository. Project commands and tests were not run during this README review.

## License

No license file is present in the repository, so usage and redistribution terms are not specified.
