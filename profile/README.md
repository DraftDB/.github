<p align="center">
  <a href="https://draftdb-vitrine.vercel.app/"><img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/banniere.png" alt="DraftDB : dessinez votre base, gardez chaque version" width="100%"></a>
</p>

<p align="center">
  <a href="https://draftdb-vitrine.vercel.app/"><b>Site</b></a> ·
  <a href="https://draftdb-vitrine.vercel.app/docs/"><b>Documentation</b></a> ·
  <a href="#démarrage-rapide"><b>Installer</b></a> ·
  <a href="#où-en-est-le-projet"><b>Avancement</b></a> ·
  <a href="#contribuer"><b>Contribuer</b></a> ·
  <a href="https://draftdb-vitrine.vercel.app/contact/"><b>Contact</b></a>
</p>

Le schéma d’une base de données se décide à plusieurs, mais il finit souvent éparpillé entre une photo de tableau blanc, un script oublié et la mémoire de quelqu’un. **DraftDB** le garde au même endroit : un dessin que tout le monde comprend, et le script SQL qui lui correspond.

L’éditeur s’utilise dès maintenant, gratuitement et sans compte. Le serveur, qui ajoute les projets partagés et les versions, est **en développement**.

<p align="center">
  <img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/editeur.webp" alt="L’éditeur DraftDB : la liste des tables à gauche, le schéma et ses relations à droite" width="100%">
</p>

## Sommaire

- [Comment on s’en sert](#comment-on-sen-sert)
- [Ce que fait l’éditeur](#ce-que-fait-léditeur)
- [Démarrage rapide](#démarrage-rapide)
- [Où en est le projet](#où-en-est-le-projet)
- [Rôles et droits](#rôles-et-droits)
- [Architecture](#architecture)
- [L’API en bref](#lapi-en-bref)
- [Vos données](#vos-données)
- [Tests et qualité](#tests-et-qualité)
- [Questions fréquentes](#questions-fréquentes)
- [Contribuer](#contribuer)
- [Licence](#licence)

## Comment on s’en sert

1. **Posez une table.** Un nom, des colonnes, des types : elle apparaît sur le plan.
2. **Ajoutez la suivante.** Déplacez les tables librement, le schéma reste lisible.
3. **Tirez un lien.** Glissez d’une colonne à l’autre : la clé étrangère est créée.
4. **Récupérez le SQL.** Le script suit votre dessin, prêt à être copié.

## Ce que fait l’éditeur

Tout ce qui suit fonctionne dans le navigateur, sans serveur.

| Pour | Ce qu’il propose |
|---|---|
| **Dessiner** | Tables, vues, colonnes, index, relations et contraintes, avec des zones et des notes pour s’y retrouver |
| **Importer** | Une base existante, depuis du SQL, du DBML ou du JSON |
| **Exporter** | SQL, DBML, JSON, PNG, JPG et SVG |
| **Partir d’un modèle** | 50 schémas d’applications connues, prêts à ouvrir |
| **Ranger** | Disposition automatique, et annulation des modifications |
| **Travailler à son goût** | Thème clair ou sombre, interface en 22 langues |

**Sept moteurs** sont proposés : PostgreSQL, MySQL, MariaDB, SQL Server, SQLite, CockroachDB et ClickHouse.

<table>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/usage-sql.webp" alt="La fenêtre Exporter SQL et le script PostgreSQL produit"><br><b>Exporter le script SQL</b></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/usage-dbml.webp" alt="Le texte DBML à gauche et le schéma à droite"><br><b>Lire le schéma en DBML</b></td>
  </tr>
  <tr>
    <td width="50%"><img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/usage-importer.webp" alt="Le menu Importer Base de Données : JSON, SQL, DBML et dump SQL"><br><b>Importer une base</b></td>
    <td width="50%"><img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/usage-sombre.webp" alt="Un schéma complet en thème sombre"><br><b>Travailler en thème sombre</b></td>
  </tr>
</table>

### Quel format d’export choisir

| Format | À quoi il sert |
|---|---|
| SQL | Créer la base |
| DBML | Garder le schéma sous forme de texte, facile à relire et à comparer |
| JSON | Sauvegarder le diagramme et le rouvrir plus tard |
| PNG, JPG, SVG | L’insérer dans un rapport ou une présentation |

## Démarrage rapide

### L’éditeur seul

Il faut Git et Node.js 24.

```bash
git clone https://github.com/DraftDB/draftdb-front.git
cd draftdb-front
npm install
npm run dev
```

L’éditeur s’ouvre sur `http://localhost:5173`. Vos schémas restent dans le navigateur.

### Avec le serveur

Il faut en plus Docker et [`uv`](https://docs.astral.sh/uv/), qui installe la bonne version de Python.

**1. Démarrez la base et l’API**, dans un nouveau terminal :

```bash
git clone https://github.com/DraftDB/draftdb-back.git
cd draftdb-back
cp .env.example .env
docker compose up -d
uv sync --all-groups
uv run fastapi dev
```

Au premier lancement, PostgreSQL met quelques secondes à créer la base. Pendant ce temps, `/api/health` répond `503`.

**2. Reliez l’éditeur**, depuis le dossier `draftdb-front` :

```bash
cp .env.example .env.local
npm run dev
```

> [!WARNING]
> L’identification est provisoire et ne protège rien. N’exposez pas ce serveur sur Internet.

Pour les réglages, Windows ou un problème au démarrage, suivez [la documentation](https://draftdb-vitrine.vercel.app/docs/#configurer).

## Où en est le projet

Le mode équipe prévoit 27 fonctions. **Neuf sont prêtes côté serveur**, au 15 décembre 2026.

| Étape | Prêt | À venir |
|---|---|---|
| **Accéder** | | Créer un compte, s’authentifier, modifier son mot de passe |
| **Préparer un projet** | Créer un projet, l’ouvrir, importer un dump | Inviter un participant, modifier les rôles, retirer un participant |
| **Concevoir à plusieurs** | Ajouter, modifier et supprimer une table, relier deux tables | Vérifier la cohérence, travailler en temps réel en demandant et en rendant la main, discuter |
| **Valider et livrer** | Nommer une version, la consulter | Comparer deux versions, les soumettre et les approuver, générer la migration, exporter en SQL depuis le serveur |

L’état détaillé est tenu à jour dans [`docs/API.md`](https://github.com/DraftDB/draftdb-back/blob/main/docs/API.md).

<details>
<summary><b>Les limites à connaître avec le serveur</b></summary>

<br>

- Il n’y a pas encore de liste des projets du serveur. Pour en ouvrir un autre, il faut son adresse, `/diagrams/<id_projet>`.
- La position et la couleur des tables, les index, les zones et les notes restent dans le navigateur.
- Une modification envoyée au serveur ne s’annule pas avec Ctrl+Z.
- L’image Docker de l’éditeur démarre en mode local.

</details>

## Rôles et droits

Les rôles se donnent projet par projet, et une personne peut en cumuler plusieurs. Le serveur les vérifie à chaque demande.

| Rôle | Ce qu’il permet |
|---|---|
| **Participant** | Ouvrir le projet et consulter ses versions |
| **Concepteur** | Ajouter, modifier et supprimer des tables et des relations |
| **Relecteur** | Approuver ou refuser une version (à venir) |
| **Responsable** | Importer un dump et créer des versions. Il y en a un seul par projet |

## Architecture

```mermaid
flowchart LR
    E["Éditeur<br/>React, TypeScript"] -->|"HTTP, JSON"| S["Serveur<br/>FastAPI, SQLAlchemy"]
    E --- N[("Navigateur<br/>IndexedDB")]
    S --> B[("PostgreSQL 16<br/>19 tables")]
```

| Partie | Rôle | Technologies | Dépôt |
|---|---|---|---|
| **Éditeur** | Dessiner, importer, exporter | React 18, TypeScript, Vite, Tailwind CSS, React Flow, Monaco | [`draftdb-front`](https://github.com/DraftDB/draftdb-front) |
| **Serveur** | Vérifier les droits et les règles, enregistrer | Python 3.13, FastAPI, SQLAlchemy 2, Pydantic 2 | [`draftdb-back`](https://github.com/DraftDB/draftdb-back) |
| **Base** | Conserver les projets, les schémas et les versions | PostgreSQL 16 | [`draftdb-back`](https://github.com/DraftDB/draftdb-back/tree/main/db) |

### Le trajet d’une modification

Voici ce qui se passe quand on ajoute une table à un projet partagé. Si une étape échoue, rien n’est enregistré.

```mermaid
sequenceDiagram
    participant E as Éditeur
    participant S as Serveur
    participant B as PostgreSQL
    E->>S: Envoie la table
    S->>S: Vérifie l’identité, le rôle et la table
    S->>B: Écrit la table et l’historique, en une transaction
    B-->>S: Confirme
    S-->>E: Renvoie la table et les avertissements
    E->>E: Affiche la table
```

### Les principes

- **Le serveur fait foi.** Il vérifie les droits et les règles avant chaque écriture, et numérote les modifications dans l’ordre.
- **Une table supprimée n’est pas perdue.** Elle est masquée, et l’API permet de la restaurer.
- **Un projet n’est lié à aucun moteur.** On choisit le dialecte à l’import et à l’export.
- **Les identifiants ne changent jamais.** Ceux que donne l’éditeur sont conservés par le serveur.

Pour aller plus loin, lisez [`docs/ARCHITECTURE.md`](https://github.com/DraftDB/draftdb-back/blob/main/docs/ARCHITECTURE.md).

## L’API en bref

Quand le serveur tourne, la documentation interactive est sur `http://127.0.0.1:8000/api/docs`. Cet exemple crée un projet avec un utilisateur des données de test :

```bash
curl -X POST http://127.0.0.1:8000/api/projets \
  -H "X-User-Id: 00000000-0000-0000-0000-000000000001" \
  -H "Content-Type: application/json" \
  -d '{"nom": "Boutique en ligne", "description": "Schéma de la boutique"}'
```

<details>
<summary><b>Les principales routes</b></summary>

<br>

| Route | Effet | Qui peut |
|---|---|---|
| `GET /api/health` | État de l’API et de la base | Tout le monde |
| `POST /api/projets` | Créer un projet | Utilisateur identifié |
| `GET /api/projets/{id}` | Ouvrir un projet | Participant |
| `POST /api/projets/{id}/import` | Importer un dump | Responsable |
| `POST /api/projets/{id}/tables` | Ajouter une table | Concepteur |
| `PATCH /api/projets/{id}/tables/{table}` | Modifier une table | Concepteur |
| `DELETE /api/projets/{id}/tables/{table}` | Supprimer une table | Concepteur |
| `POST /api/projets/{id}/relations` | Relier deux tables | Concepteur |
| `DELETE /api/projets/{id}/relations/{relation}` | Supprimer une relation | Concepteur |
| `POST /api/projets/{id}/versions` | Créer une version nommée | Responsable |
| `GET /api/projets/{id}/versions` | Lister les versions | Participant |
| `GET /api/projets/{id}/versions/{version}` | Consulter une version | Participant |

</details>

Les entrées, les sorties et les erreurs de chaque route sont dans [`docs/CONTRAT_API.md`](https://github.com/DraftDB/draftdb-back/blob/main/docs/CONTRAT_API.md).

## Vos données

- **Sans serveur**, vos schémas sont enregistrés dans votre navigateur. Exportez-les en JSON pour les sauvegarder ou changer d’ordinateur.
- **Avec le serveur**, le fichier d’un dump est analysé dans le navigateur. Le serveur reçoit le schéma obtenu, jamais le fichier ni les données qu’il contient.

## Tests et qualité

Au 22 décembre 2026, **1 982 tests** couvrent le projet. GitHub Actions les relance quand une modification est proposée.

| Où | Tests | Commande |
|---|---:|---|
| Éditeur | 1 620 | `npm run test:ci` |
| Serveur | 250 | `uv run pytest` |
| De bout en bout, dans Firefox | 112 | `npm run test:e2e` |

## Questions fréquentes

<details>
<summary><b>Faut-il créer un compte ?</b></summary>

<br>

Non. L’éditeur s’utilise sans compte. Les comptes arriveront avec le mode équipe.

</details>

<details>
<summary><b>Peut-on déjà travailler à plusieurs en même temps ?</b></summary>

<br>

Pas encore. Le serveur enregistre déjà des projets partagés, mais le temps réel et les invitations restent à faire.

</details>

<details>
<summary><b>DraftDB se connecte-t-il à ma base ?</b></summary>

<br>

Non. Vous lui donnez un script ou un export de votre base, et il en tire le schéma. De même, il produit un script SQL que vous exécutez vous-même.

</details>

<details>
<summary><b>Quelle différence avec ChartDB ?</b></summary>

<br>

L’éditeur de DraftDB est adapté de ChartDB, version 1.20.1. DraftDB y ajoute un serveur, pour les projets partagés, les droits et les versions.

</details>

## Contribuer

Une idée ou un problème ? Ouvrez un ticket sur [l’éditeur](https://github.com/DraftDB/draftdb-front/issues) ou sur [le serveur](https://github.com/DraftDB/draftdb-back/issues). Pour proposer du code :

1. Créez une branche à partir de `develop`.
2. Faites votre changement, avec les tests qui vont avec.
3. Lancez les vérifications du dépôt concerné.
4. Ouvrez une demande de fusion vers `develop`.

Les conventions de l’éditeur sont dans [`CONTRIBUTING.md`](https://github.com/DraftDB/draftdb-front/blob/main/CONTRIBUTING.md).

## Licence

DraftDB est libre, sous licence [AGPL-3.0](https://github.com/DraftDB/draftdb-front/blob/main/LICENSE). Si vous le modifiez et le proposez en ligne, vous devez aussi publier vos modifications.

L’éditeur est adapté de [ChartDB](https://github.com/chartdb/chartdb), © ChartDB. Merci à ses auteurs.
