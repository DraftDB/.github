<p align="center">
  <img src="https://raw.githubusercontent.com/DraftDB/.github/main/profile/banner.png" alt="DraftDB : concevez vos bases de données à plusieurs" width="100%">
</p>

**DraftDB** est une application web où une équipe dessine, discute et valide ensemble le schéma d'une base de données, puis en tire les scripts SQL prêts à être exécutés.

> **Projet en cours de construction.** Les fonctionnalités ci-dessous sont celles visées pour la version 1.0 ; elles arrivent sprint après sprint.

## Ce que l'on pourra faire

| | |
|---|---|
| **Éditer à plusieurs** | Un même schéma, en temps réel, avec la présence des autres participants |
| **Remonter le temps** | Chaque modification est journalisée : on peut revenir à n'importe quel état |
| **Faire valider** | Une version nommée est soumise à un relecteur, qui l'approuve ou la refuse avec un motif |
| **Partir de l'existant** | Importer le dump d'une base MySQL ou PostgreSQL pour obtenir son schéma |
| **Livrer du SQL** | Scripts de création et de migration pour MySQL et PostgreSQL, avec les pertes annoncées avant téléchargement |
| **Discuter sur place** | Un fil de discussion par table ou par colonne |

## Nos principes

- **Rien ne s'efface.** Les suppressions sont logiques et l'historique est conservé.
- **Le serveur fait foi.** Les droits sont vérifiés côté serveur, pour chaque action.
- **Vos données restent chez vous.** Aucun service extérieur, et le contenu d'un dump importé n'est jamais conservé : il est analysé dans le navigateur, seul le schéma obtenu est envoyé.

## Comment ça marche

```mermaid
flowchart LR
    N["Navigateur<br/>éditeur ChartDB adapté"] -->|"HTTPS /api"| A["API FastAPI"]
    N -.->|"temps réel (WebSocket)"| T["Serveur temps réel"]
    A --> P[("PostgreSQL")]
    T --> P
```

## Les dépôts

| Dépôt | Contenu | Technologies |
|---|---|---|
| [`draftdb-front`](https://github.com/DraftDB/draftdb-front) | L'éditeur de schémas, adapté de [ChartDB](https://github.com/chartdb/chartdb) | TypeScript, React |
| [`draftdb-back`](https://github.com/DraftDB/draftdb-back) | L'API et la base de données | Python, FastAPI, PostgreSQL |

## Licence

Le front est dérivé de ChartDB, publié sous licence **AGPL-3.0** : la licence d'origine est conservée dans `draftdb-front`.

---

<sub>Projet réalisé dans le cadre de la SAÉ 5.A.01 — BUT3 Informatique, IUT de Montreuil.</sub>
