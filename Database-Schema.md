# Схема базы данных

## Структура таблиц

### Таблица: user

| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| id | INTEGER | Уникальный идентификатор | PRIMARY KEY, AUTOINCREMENT |
| username | VARCHAR(50) | Имя пользователя | NOT NULL, UNIQUE |
| password_hash | VARCHAR(128) | Хэш пароля | NOT NULL |

### Таблица: country

| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| id | INTEGER | Уникальный идентификатор | PRIMARY KEY, AUTOINCREMENT |
| name | VARCHAR(100) | Название страны | NOT NULL |
| capital | VARCHAR(100) | Столица | |
| language | VARCHAR(50) | Язык | |
| population_country | INTEGER | Население | |
| square_country | REAL | Площадь (км²) | |
| currency | VARCHAR(3) | Код валюты | |
| head_country | VARCHAR(100) | Глава государства | |
| flag_image | BLOB | Изображение флага | |

### Таблица: region

| Поле | Тип | Описание | Ограничения |
|------|-----|----------|-------------|
| id | INTEGER | Уникальный идентификатор | PRIMARY KEY, AUTOINCREMENT |
| name | VARCHAR(100) | Название региона | NOT NULL |
| capital_region | VARCHAR(100) | Административный центр | |
| population_region | INTEGER | Население | |
| square_region | REAL | Площадь (км²) | |
| country_id | INTEGER | Ссылка на страну | FOREIGN KEY → country(id), ON DELETE CASCADE |

## Связи между таблицами

- **user** ⟷ **country**: Нет прямой связи
- **user** ⟷ **region**: Нет прямой связи
- **country** ⟷ **region**: Один-ко-многим (1:N)
  - Одна страна может иметь много регионов
  - Region.country_id ссылается на Country.id
  - При удалении страны все её регионы удаляются автоматически (CASCADE)

### Пример создания БД

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE user (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    password_hash VARCHAR(128) NOT NULL
);

CREATE TABLE country (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(100) NOT NULL,
    capital VARCHAR(100),
    language VARCHAR(50),
    population_country INTEGER,
    square_country REAL,
    currency VARCHAR(3),
    head_country VARCHAR(100),
    flag_image BLOB
);

CREATE TABLE region (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(100) NOT NULL,
    capital_region VARCHAR(100),
    population_region INTEGER,
    square_region REAL,
    country_id INTEGER NOT NULL,
    FOREIGN KEY (country_id) REFERENCES country(id) ON DELETE CASCADE
);