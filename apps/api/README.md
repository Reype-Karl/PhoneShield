API (ASP.NET Core) — instructions d'initialisation

Recommandation pour création du projet API dans le monorepo:

1) Créer le projet:
   cd apps
   dotnet new webapi -o api --no-https

2) Si tu utilises Entity Framework Core / PostgreSQL:
   dotnet add apps/api package Npgsql.EntityFrameworkCore.PostgreSQL
   dotnet add apps/api package Microsoft.EntityFrameworkCore.Design

3) Configuration de la chaîne de connexion en développement:
   - utiliser appsettings.Development.json ou variables d'environnement
   - exemple: "Host=localhost;Port=5432;Database=phoneshield_dev;Username=phoneshield;Password=change_me"

4) Pour lancer en mode dev (watch):
   dotnet watch --project apps/api

5) Migrations EF Core (depuis la racine ou dossier api):
   cd apps/api
   dotnet ef migrations add InitialCreate
   dotnet ef database update

6) Notes:
   - .gitignore racine inclut bin/ obj/
   - Pour intégrer au monorepo npm-side: le package.json racine gère les workspaces Node; les projets .NET restent gérés par dotnet CLI
