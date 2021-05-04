# Backend Routes (API)
## Authentication
* **/api/auth/login (POST)** - for logging in.
* **/api/auth/signup (POST)** - creates a new user.
* **/api/auth/logout (GET)** - logs out current user.

## Restaurants
* **/api/restaurants (GET)** - shows all restaurants in San Francisco.
* **/api/restaurants/:restaurantId (GET)** - gets menu items for a restaurant.
* **/api/restaurants/cuisines/:cuisineId (GET)** - gets restaurants for a particular cuisine.

## Cart
* **/api/cart (GET)** - gets items in the cart.
* **/api/cart (POST)** - adds an item to the cart.
* **/api/cart/:cartItem (PATCH, DELETE)** - updates or deletes an item in the cart.

## Checkout/Orders
* **/api/orders (POST)** - creates new order.
* **/api/orders (GET)** - gets user's previous orders.
* **/api/orders/:orderId (GET)** - gets a particular order.
* **/api/orders/:orderId (PATCH, DELETE)** - updates or deletes an order (can only be done if order is not completed).
