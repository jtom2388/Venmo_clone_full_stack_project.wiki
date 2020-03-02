# API Endpoints
## `users`
* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `transactions`
* `GET /api/transactions` - returns relevant transactions (filtered by data/params)
* `GET /api/transactions/:id` - returns transactions
* `POST /api/transactions` - creates transactions
## `requests`
* `GET /api/transactions` - returns relevant requests (filtered by data/params)
* `GET /api/transactions/:id` - returns request
* `POST /api/transactions` - creates request
* `DELETE /api/transactions/:id` - deletes request