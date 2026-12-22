<p align="center">
  <a href="https://draftdb-vitrine.vercel.app/"><img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/banniere.png" alt="DraftDB : dessinez votre base, gardez chaque version" width="100%"></a>
</p>

<p align="center">
  <a href="https://draftdb-vitrine.vercel.app/"><b>Site</b></a> ·
  <a href="https://draftdb-vitrine.vercel.app/docs/"><b>Documentation</b></a> ·
  <a href="#installer-léditeur"><b>Installer</b></a> ·
  <a href="https://draftdb-vitrine.vercel.app/contact/"><b>Contact</b></a>
</p>

Le schéma d’une base de données se décide à plusieurs, mais il finit souvent éparpillé entre une photo de tableau blanc, un script oublié et la mémoire de quelqu’un. **DraftDB** le garde au même endroit : un dessin que tout le monde comprend, et le script SQL qui lui correspond.

<p align="center">
  <img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/editeur.webp" alt="L’éditeur DraftDB : la liste des tables à gauche, le schéma et ses relations à droite" width="100%">
</p>

## Ce que l’éditeur fait déjà

Il s’utilise seul, sans compte ni serveur. Vos schémas restent dans votre navigateur.

- **Dessiner** des tables, des colonnes, des index et des relations, avec des zones et des notes.
- **Importer** une base existante depuis du SQL, du DBML ou du JSON.
- **Exporter** en SQL, DBML, JSON, PNG, JPG ou SVG.
- **Choisir son moteur** : PostgreSQL, MySQL, MariaDB, SQL Server, SQLite, CockroachDB ou ClickHouse.
- **Partir d’un modèle** parmi 50 schémas d’applications connues.

## Le travail en équipe

Un serveur ajoute les projets partagés, les droits et les versions. Cette partie est **en développement**.

| Prêt côté serveur | À venir |
|---|---|
| Créer et ouvrir un projet partagé | Comptes, invitations et rôles |
| Importer le dump d’une base | Travail simultané en temps réel |
| Ajouter, modifier, supprimer et relier des tables | Discussions sur une table ou une colonne |
| Nommer une version et la consulter | Comparaison, approbation et scripts de migration |

L’identification est encore provisoire : ne mettez pas le serveur sur Internet pour le moment. Le détail est dans [l’état de l’API](https://github.com/DraftDB/draftdb-back/blob/main/docs/API.md).

## Installer l’éditeur

Il faut Git et Node.js 24.

```bash
git clone https://github.com/DraftDB/draftdb-front.git
cd draftdb-front
npm install
npm run dev
```

L’éditeur s’ouvre sur `http://localhost:5173`. Pour y ajouter le serveur, suivez [la documentation](https://draftdb-vitrine.vercel.app/docs/#serveur).

## Comment c’est construit

```mermaid
flowchart LR
    E["Éditeur<br/>React, TypeScript"] -->|"HTTP, JSON"| S["Serveur<br/>FastAPI, SQLAlchemy"]
    S --> B[("PostgreSQL 16")]
```

| Dépôt | Contenu |
|---|---|
| [`draftdb-front`](https://github.com/DraftDB/draftdb-front) | L’éditeur de schémas |
| [`draftdb-back`](https://github.com/DraftDB/draftdb-back) | L’API et la base de données |

Trois règles guident le projet :

- **Le serveur fait foi.** Il vérifie les droits et les règles avant chaque écriture.
- **Une table supprimée n’est pas perdue.** Elle est masquée et peut être restaurée.
- **Vos données restent chez vous.** Le contenu d’un dump importé dans un projet n’est jamais envoyé au serveur, seul le schéma l’est.

## Contribuer

Une idée ou un problème ? Ouvrez un ticket sur [l’éditeur](https://github.com/DraftDB/draftdb-front/issues) ou sur [le serveur](https://github.com/DraftDB/draftdb-back/issues). Le guide est dans [`CONTRIBUTING.md`](https://github.com/DraftDB/draftdb-front/blob/main/CONTRIBUTING.md).

## Licence

DraftDB est libre, sous licence [AGPL-3.0](https://github.com/DraftDB/draftdb-front/blob/main/LICENSE). Son éditeur est adapté de [ChartDB](https://github.com/chartdb/chartdb), © ChartDB.
