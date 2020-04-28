# Backend Routes

### `html` 
- `GET /StaticPagesController#root`

### `users`
- `POST /api/users` -Creates a new User
- `GET /api/users/:id` -shows basic user information and list of orders

### `session`
- `POST /api/session` -Logs the user in
- `DELETE /api/session` -Logs the user out

### `categories`
- `GET /api/categories/` -index page for all categories returns each category along with 3-6 items
- `GET /api/categories/:id` -show page for a category

### `products`
- `GET /api/products/:id` -show page for a product

### `box`
- `GET /api/box` -shows the logged in user's
- `PATCH /api/box` -edits the logged in user's box

### `orders`
- `GET /api/orders/` -index page for all a users orders
- `GET /api/orders/:id` -show page for a single order

### `subscriptions`
- `GET /api/subscriptions` -index page for all a user's subscriptions
- `GET /api/subscriptions/:id` -show page for a single subscription
- `POST /api/subscriptions` -creates a subscription 
- `PATCH` /api/subscriptions/:id` -updates a subscription
- `DELETE /api/subscriptions/:id` -deletes a subscription

