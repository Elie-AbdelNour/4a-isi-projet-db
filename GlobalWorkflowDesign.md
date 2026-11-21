```mermaid
flowchart LR
    FRONT["<b>Front-end</b><br/>HTML / CSS / JS, appels avec fetch<br/><i>4a-isi-projet-front</i>"]
    API["<b>Back-end FastAPI</b><br/>routes de l'API, authentification, règles métier<br/><i>4a-isi-projet-back</i>"]
    ORM["<b>SQLModel / SQLAlchemy</b><br/>PRAGMA foreign_keys = ON à chaque connexion"]
    DB[("<b>SQLite</b> : pol-eat-heck.db<br/><i>4a-isi-projet-db</i>")]

    FRONT -- "HTTP + JSON<br/>(token pour les routes protégées)" --> API
    API -- "objets Python" --> ORM
    ORM -- "SQL paramétré, transactions" --> DB
```
