## HTML
- `GET` - `StaticPagesController#root`

## API Endpoints
### `users`
- `POST /api/users` - sign up

### `games`
- `GET /api/games` - returns all games
- `GET /api/games/:game_id` - returns the game details page

### `cart`
- `GET /api/cart` - returns the current user's cart
- `PATCH /api/cart` - edit items in current user's cart

### `review`
- `GET /api/games/game_id/reviews/` - return all review for specific game
- `POST /api/reviews/` - current user create new review
- `PATCH /api/reviews/` - current user update own review
- `DELETE /api/reviews/` - current user delete own review

