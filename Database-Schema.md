## Users

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| username  | string  | not null  |
| email  |  string | not null, unique  |
| password  | binary  | not null  |

## Puzzles

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| number | integer  | not null  |
| content  | string  | nullable  |
| userId  | integer  | foreign key: Users, not null  |
| notebookId  | integer  | foreign key: Notebooks, nullable  |

## Packs

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| number  | integer  | not null  |
| userId  | integer  | foreign key: Users, not null  |

## Tags

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| name  | string  | not null  |
| userId  | integer  | foreign key: Users, not null  |

## Join Tables

### NoteTags

| column name  | data type  | details  |
|:-:|:-:|:-:|
|noteId   | integer  | not null  |
| tagId  | integer  | not null  |