# Backend Routes
## HTML
- `Get /` - `StaticPagesController#root
## API Endpoints
- `users`
    - `GET /api/users/userId` - User show page(library)
    - `POST /api/users` - Sign up
- `session`
    - `POST /api/session` - Log in
    - `DELETE /api/session` - Log out
- `games`
    - `GET /api/games` - Index of all games
    - `GET /api/games/:id` - Show page of one game
- `reviews`
    - `POST /api/reviews` - Create a review
    - `PATCH /api/reviews/:id` - Edit a review
    - `DELETE /api/reviews/:id` - Delete a review