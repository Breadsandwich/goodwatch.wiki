| column name | datatype | details |
| ----------- | -------- | ------- |
| Header      | Title    | ------- |
| Paragraph   | Text     | ------- |

## `watchlists`
| column name | datatype | details |
| ----------- | -------- | ------- |
| name        | varchar  | ------- |
| userId      | integer  | ------- |
| showId      | integer  | ------- |
* `userId` references `Users` table
* `showId` references `Shows` table

## `reviews`
| column name | datatype | details |
| ----------- | -------- | ------- |
| reviewId      | integer    | not null, primary key |
| userId      | integer    | not null, foreign key |
| showId      | integer    | not null, foreign key |
| review      | text    | not null, primary key |
| rating      | numeric    | not null, primary key |
