# SQLBox

SQLBox is an early prototype for turning a directory of SQL files into a
repeatable local database. Development continues in
[SQLParcel](https://github.com/AnthonyPWatts/SQLDockerDeployKit#local-development).
The prototype and its [MIT licence](LICENSE) remain here for reference.

## Move a SQLBox project to SQLParcel

Keep your script directory. The [MoviesDB example](examples/MoviesDB) works
unchanged with SQLParcel's SQL Server provider. Follow the
[local setup instructions](https://github.com/AnthonyPWatts/SQLDockerDeployKit#local-development)
to install the .NET 10 tool. With the tool on your PATH, run these commands
from the SQLBox checkout in PowerShell.

```powershell
sqlparcel build ./examples/MoviesDB --provider sqlserver --tag sqlbox-movies:dev
$env:MSSQL_SA_PASSWORD = 'Sp1!' + [guid]::NewGuid().ToString('N')
sqlparcel start sqlbox-movies:dev --name sqlbox-movies --port 0
```

Run `sqlparcel reset sqlbox-movies` to discard changes and recreate the
database from the same image. Run `sqlparcel remove sqlbox-movies` to remove
the instance and its disposable data.

See the [migration guide](https://github.com/AnthonyPWatts/SQLDockerDeployKit/blob/main/docs/migration.md)
for provider differences, Docker and Azure compatibility.
