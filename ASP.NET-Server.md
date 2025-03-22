# Egroo Server Documentation

## Requirements
- **dotnet 8.0**: You can use [Visual Studio 2022 17.4 or higher](https://visualstudio.microsoft.com/downloads/) or install [dotnet-8.0 SDK and runtime](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) and use your favorite editor like [Visual Studio Code](https://code.visualstudio.com/) (Required)
- **ASP.NET and web development** workload
- [PostgreSQL (Npgsql)](https://www.postgresql.org/) or [SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) (Required)
- [pgAdmin](https://www.pgadmin.org/) or [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms) to view and edit the database (optional)

## Dependencies
- [Egroo Server](https://www.nuget.org/packages/jihadkhawaja.chat.server) NuGet Package

## Usage

### Solution (.sln)
1. Inside the solution, apply this command in the developer console in Visual Studio when you first launch the project or in a terminal inside the project **src** folder root:
    ```
    dotnet restore
    ```
2. Set multiple project startup:
    - Right-click the solution and select **Properties**.
    - Select **Multiple startup projects**.
    - Select `Egroo.MAUI` and `Egroo.Server` to start.
    - Position `Egroo.Server` above `Egroo.MAUI` to start before it.

### Server
1. Create **appsettings.json** (Production) and **appsettings.Development.json** (Development) files in the server project root.
    - Set the "Build Action" to "Content" and "Copy to Output Directory" to "Copy if newer" for each file.
    - Paste the following into **appsettings.json** and configure your connection parameters:
    ```json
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
        "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassword;Database=egroodb;"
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
    - Paste the following into **appsettings.Development.json** and configure your connection parameters:
    ```json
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
        "DefaultConnection": "Server=localhost;Port=5432;User Id=postgres;Password=yourpassword;Database=Egroodb;"
      }
    }
    ```
2. Set your database connection strings in **appsettings.json** and **appsettings.Development.json**.
3. Test your database connection:
    - In the Package Manager Console (Ctrl+`):
    ```
    Add-Migration [your migration name]
    ```
    - Or CLI:
    ```
    dotnet ef migrations add init
    ```
4. Update the database:
    - This can be automated by setting `autoMigrateDatabase` param to `true` in the Server `Program.cs` or you can do it manually using:
    ```
    Update-Database
    ```
    - Or CLI:
    ```
    dotnet ef database update
    ```

### Common Issues
- If your database is set up correctly, you should find the database along with your models' tables added to it.
- If your database is not updating, delete your old database and try again. Otherwise, open an issue.