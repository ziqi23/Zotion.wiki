## API Endpoints (Backend Routes)

- `users`
  - `GET /api/users` - returns the logged-in user's information
  - `POST /api/users` - sends user inputted login data to backend and perform authentication

- `session`
  - `POST /api/session` - log in
  - `DELETE /api/session` - log out

- `journals`
  - `GET /api/journals` - retrieves journals for the user currently logged in as well as references to `pages` contained within each journal
  - `GET /api/journals/:id` - retrieves specific journal by id
  - `POST /api/journals` - creates a new journal
  - `PATCH /api/chirps/:id` - updates an attribute within an existing journal
  - `DELETE /api/chirps/:id` - deletes an existing journal