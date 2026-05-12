## 📊 Schémas de la base de données 
<p align="center">
<img width="674" height="347" alt="Untitled diagram-2026-05-12-132652" src="https://github.com/user-attachments/assets/d0a34507-26ae-4361-9fe7-8c8d713c0898" />
</p>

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
