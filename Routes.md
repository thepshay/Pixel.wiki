## HTML
- `GET` - `StaticPagesController#root`

## API Endpoints
### `users`
- `GET /api/user/user_id` - returns list of games in a user's library
- `POST /api/users` - sign up

### `games`
- `GET /api/game/game_id` - returns the game details page

### `cart`
- `GET /api/users/:id/cart - returns the user's cart
- `POST /api/users/:id/cart` - add item to card
- `DELETE /api/users/:id/cart` - remove item from card