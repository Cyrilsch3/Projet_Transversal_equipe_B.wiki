## 📊 Schémas de la base de données 
<p align="center">
<img width="500" height="672" alt="Cascade Hasmany Flow-2026-05-13-083431" src="https://github.com/user-attachments/assets/050e6fcc-f90c-40a8-a8d4-ceb60b926b32" />
</p>

### Légende du schéma :

* PK (Primary Key) : Clé primaire (identifiant unique de la table).

* FK (Foreign Key) : Clé étrangère (référence l'ID de l'utilisateur).

* UK (Unique Key) : Clé unique (pour id_carte afin d'éviter qu'une même carte appartienne à deux personnes).

* ||--o{ : Représente la relation "1 à plusieurs" (Un User peut avoir plusieurs Logs, mais un Log n'appartient qu'à un seul User).

## ⚙️ Code SQL
```SQL
CREATE TABLE IF NOT EXISTS Users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    Username VARCHAR(255) NOT NULL,
    id_carte INTEGER NOT NULL,
    inside BOOLEAN NOT NULL DEFAULT 0,
    createdAt DATETIME NOT NULL,
    updatedAt DATETIME NOT NULL
);

CREATE TABLE IF NOT EXISTS `Logs` (
    `id` INTEGER PRIMARY KEY AUTOINCREMENT,
    `username` VARCHAR(255) NOT NULL,
    `id_carte` VARCHAR(255) NOT NULL,
    `action` VARCHAR(255) NOT NULL CHECK (`action` IN ('entree', 'sortie')),
    `timestamp` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP
);
