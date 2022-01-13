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