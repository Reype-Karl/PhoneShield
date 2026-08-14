PhoneShield — Monorepo (MVP skeleton)

But: ceci est uniquement l'initialisation du monorepo et des fichiers de configuration de développement. Ne contient pas encore les apps (Nuxt/.NET) — tu installeras/initialiseras les projets ensuite.

Principes:
- npm workspaces (npm >= 9) pour gérer frontend (apps/frontend), backend API (apps/api) et worker (apps/worker) dans le même repo
- PostgreSQL en développement via Docker Compose
- apps et packages partagés dans apps/* et packages/*

Pré-requis locaux:
- Node.js (LTS) >= 18 et npm >= 9
- .NET SDK 10 (pour ASP.NET Core 10 et Worker)
- Docker & Docker Compose

Démarrage rapide:
1) Cloner / positionner le repo et ouvrir un terminal à la racine.
2) Installer les dépendances (workspaces):
   npm install

3) Lancer PostgreSQL en local (docker):
   docker compose up -d
   - Postgres accessible sur localhost:5432
   - Adminer UI: http://localhost:8080

4) Créer/initialiser les projets (exemples):
   - Frontend (Nuxt 4):
     npx nuxi init apps/frontend
     cd apps/frontend && npm install

   - Backend (ASP.NET Core Web API):
     dotnet new webapi -o apps/api --no-https
     (puis ouvrir le projet: apps/api)

   - Worker (.NET Worker):
     dotnet new worker -o apps/worker

5) Connexion API → Postgres: utiliser les variables d'environnement du fichier .env (ou appsettings.Development.json). Voir .env.example

Notes sur npm workspaces:
- Les workspaces sont définis dans le package.json racine (workspaces: ["apps/*","packages/*"]).
- Pour exécuter un script dans un workspace: npm run dev --workspace=apps/frontend
- Pour ajouter une dépendance à un workspace: npm install pkg -w apps/frontend

Ressources utiles:
- npm workspaces: https://docs.npmjs.com/cli/v9/using-npm/workspaces

Prochaines étapes proposées:
- Tu initialises apps/frontend via nuxi (Nuxt 4) et apps/api/apps/worker avec dotnet new
- On ajoutera ensuite une configuration TypeScript partagée (packages/shared) et un exemple de connexion EF Core

Si tu veux, je peux: 
- générer les fichiers package.json de workspace (placeholder) et README dans apps/* (je peux le faire maintenant)
- ou attendre que tu initialise Nuxt et dotnet puis aider à intégrer tout ça dans le monorepo.

