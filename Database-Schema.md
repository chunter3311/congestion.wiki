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
| movesNumber | integer  | not null  |
| stars | integer  | not null  |
| plays | integer  | not null  |
| difficulty | string  | nullable  |
| userId  | integer  | foreign key: Users, not null  |
| packId  | integer  | foreign key: Packs, nullable  |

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