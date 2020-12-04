## Users

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| username  | string  | not null  |
| email  |  string | not null, unique  |
| password  | binary  | not null  |

## Notes

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| title  | string  | default: 'Untitled', nullable  |
| content  | string  | nullable  |
| userId  | integer  | foreign key: Users, not null  |
| notebookId  | integer  | foreign key: Notebooks, nullable  |

## Notebooks

| column name  | data type  | details  |
|:-:|:-:|:-:|
|id   | integer  | primary key, not null  |
| title  | string  | not null  |
| isDefault  | boolean  | not null  |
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