# Database Schema

## Students Table

| Column | Type | Constraints |
|--------|------|-------------|
| id | INT | PRIMARY KEY |
| name | VARCHAR(100) | NOT NULL |
| surname | VARCHAR(100) | NOT NULL |
| dept | VARCHAR(50) | NOT NULL |
| email | VARCHAR(150) | UNIQUE, NOT NULL |

All operations use PostgreSQL transactions.