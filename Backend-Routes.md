# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users` - return list of users for search feature
- `POST /api/users`- sign up

### `session`
- `POST /api/session` - log in
- `DELETE /api/session`- log out

### `friendships`
- `POST /api/friendships` - add a new friend
- `DELETE /api/friendships`- remove a friend

### `expenses`
- `GET /api/expenses` - returns list of relevant expenses
- `GET /api/expenses/:id` - returns an expense
- `POST /api/expenses` - add a new expense
- `PATCH /api/expenses` - edit an expense
- `DELETE /api/expenses/:id `- remove an expense
- ['expense_detail' table will be called in when needed with a joins function for expense details]

### `comments`
- `GET /api/expenses/:expense_id/comments` - returns comments on an expense item
- `POST /api/expenses/:expense_id/comments` - add a comment on an expense item
- `DELETE /api/expenses/:expense_id/comments/:id`- remove a comment


