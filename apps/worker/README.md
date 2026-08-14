Worker (.NET) — instructions d'initialisation

Recommandation pour création du projet Worker (traitements asynchrones récurrents):

1) Créer le projet:
   cd apps
   dotnet new worker -o worker

2) Ajouter les packages requis (ex: Hangfire, EF Core, Npgsql):
   dotnet add apps/worker package Hangfire
   dotnet add apps/worker package Npgsql.EntityFrameworkCore.PostgreSQL

3) Pour lancer en développement (watch):
   dotnet watch --project apps/worker

4) Notes:
   - Hangfire utilise souvent une base (Postgres pour la prod/develop). Configure la même base de dev si nécessaire.
   - Ce worker sera intégré plus tard aux jobs récurrents et tests de numéros.
