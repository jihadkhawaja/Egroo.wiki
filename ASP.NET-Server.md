# Documentation

## Requirements
- **dotnet 8.0**, You can use [Visual Studio 2022 17.4 or higher](https://visualstudio.microsoft.com/downloads/) or install [dotnet-8.0 SDK and runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and use your favorite editor like [Visual Studio Code](https://code.visualstudio.com/) (Required)
- **ASP.NET and web development** workload
- [PostgreSQL (Npgsql)](https://www.postgresql.org/) Or [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Required)
- [pgAdmin](https://www.pgadmin.org/) Or [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) to view and edit the database (optional)

## Dependencies
- [Egroo Server](Egroohttps://www.nuget.org/packages/jihadkhawaja.chat.server) NuGet Package

## Usage
### Solution (.sln)
- Inside the solution apply this command in the developer console in Visual Studio when you first launch the project or in a terminal inside project **src** folder root.
```
dotnet restore
```
- Set multiple project startup by right clicking the solution and then properties and select multiple startup project. Select Egroo.MAUI and Egroo.Server to start, Position the Egroo.Server above Egroo.MAUI to start before it.

### Server
1. Create **appsettings.json** (Production) and **appsettings.Development.json** (Development) files in the server project root then set the "Build Action" to "Content" and "Copy to Output Directory" to "Copy if newer" for each file.
- Paste these into **appsettings.json** and configure your connection parameters.

If you're using Sql Server your appropriate connection strings and select SqlServer instead of Postgres in Program.cs in services.AddEgrooServices(...).

The JWT Secret key should be a minimum of 128 bits i.e. (16 bytes)
```
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "Serilog": {
    "WriteTo": [
      {
        "Name": "File",
        "Args": {
          "path": "logs/log.txt",
          "rollingInterval": "Day"
        }
      },
      {
        "Name": "Console",
        "Args": {
          "theme": "Serilog.Sinks.SystemConsole.Themes.AnsiConsoleTheme::Code, Serilog.Sinks.Console",
          "outputTemplate": "[{Timestamp:HH:mm:ss} {Level:u3}] {Message:lj} <s:{SourceContext}>{NewLine}{Exception}"
        }
      }
    ]
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassowrd;Database=egroodb;"
  },
  "Secrets": {
    "Jwt": "your-secret-key-here-not-less-than-32-characters"
  },
  "Encryption": {
    "Key": "Your32CharLongEncryptionKeyHere1",
    "IV": "Your16CharLongIV"
  }
}

```
- Paste these into **appsettings.Development.json** and configure your connection parameters
```
{
  "DetailedErrors": true,
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "ConnectionStrings": {
    "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassowrd;Database=Egroodb;"
  }
}

```
2. Set your database connection strings in **appsettings.json** and **appsettings.Development.json**
3. Test your database connection, in the Package Manager Console (Ctrl+`)
```
Add-Migration [your migration name]
```
Or CLI
```
dotnet ef migrations add init
```
4. Updating the database can be automated by setting autoMigrateDatabase param to true in the Server Program.cs or you can do it manually using
```
Update-Database
```
Or CLI
```
dotnet ef database update
```
#### Common Issues
- If your database is setup correctly you should find the database along with your models tables added to it.
- If your database not updating delete your old database and try again otherwise open an issue.