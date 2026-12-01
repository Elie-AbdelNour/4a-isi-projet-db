## Collaborators

- ABDEL NOUR Elie ([Elie-AbdelNour](https://github.com/Elie-AbdelNour))
- Peter ([PeterHackz](https://github.com/PeterHackz))

# Other Repo's Links:

https://github.com/Elie-AbdelNour/4a-isi-projet-front.git

https://github.com/Elie-AbdelNour/4a-isi-projet-back.git

# 4a-isi-projet-db

Base de données SQLite de l'application "Pol-eat-heck". L'application permet de consulter des produits et des menus de la semaine, et de les réserver à l'avance.

Ce dépôt contient :

- `migrations/` : les scripts SQL qui créent les tables
- `DB-Design.md` : le schéma de la base
- `GlobalWorkflowDesign.md` : les échanges entre le front, le back et la base

## Créer la base de données

Depuis la racine du dépôt, avec `sqlite3` :

```sh
sqlite3 pol-eat-heck.db < migrations/001_initial_schema.sql
```
