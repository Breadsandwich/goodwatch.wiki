# Database Schema
## `Watchlists`
| column name | datatype | details |
| ----------- | -------- | ------- |
| name        | varchar  | not null, unique |
| userId      | integer  | not null, foreignKey |
| showId      | integer  | not null, foreignKey |
* `userId` references `Users` table
* `showId` references `Shows` table

## `Reviews`
| column name | datatype | details |
| ----------- | -------- | ------- |
| reviewId      | integer    | not null, primary key |
| userId      | integer    | not null, foreign key |
| showId      | integer    | not null, foreign key |
| review      | text    | not null |
| rating      | numeric    | not null |
* `userId` references `Users` table
* `showId` references `Shows` table

## `Users`

| column name | datatype | details   |
| ----------- | -------- | -------   |
| userId      | INTEGER  | not null, PK      |
| username    | VARCHAR  | not null  100     |
| email       | VARCHAR  | not null UNIQUE 100|
|hashPassword | PASSWORD | not null   |
* `userId` references `Watchlists` table
* `userId` references `Reviews` table
