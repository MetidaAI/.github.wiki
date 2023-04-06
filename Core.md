Библиотека Core содержит модели, контроллеры, различные утилиты - для соединения с системными сервисами.

## Структура БД (pgSQL):

Таблицы:
- classes
- clients
- datasets
- dsExamples
- stats
- telemetry

### таблица сlasses
| Поле| Тип | Доп параметры            | Описание |
|-----|-----|--------------------------|----------|
| id  | int | autoincrement   NOT NULL | - |
| class  | varchar(255) | NOT NULL | Название класса |


### таблица clients
| Поле| Тип | Доп параметры            | Описание |
|-----|-----|--------------------------|----------|
| id  | int | autoincrement   NOT NULL | - |
| clientName  | varchar(255) | NOT NULL | Системное название |
| name  | text | NOT NULL | Локализованное название |
| ipAddr  | varchar(255) | NOT NULL | IP адрес |

### таблица clientsClasses

| Поле| Тип | Доп параметры            | Описание |
|-----|-----|--------------------------|| id  | int | autoincrement   NOT NULL |
| classId  | int | NOT NULL |

