# API Endpoints
## `users`
* `GET /api/users` - returns the user information of displayed transactions and for the User Search feature
* `POST /api/users` - sign up
## `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
## `transactions`
* `GET /api/transactions` - returns relevant transactions (filtered by data/params)
* `GET /api/transactions/:transId` - returns transactions
* `POST /api/transactions` - creates transactions
## `requests`
* `GET /api/requests` - returns relevant requests (filtered by data/params)
* `GET /api/requests/:reqId` - returns request
* `POST /api/requests` - creates request
* `DELETE /api/requests/:reqId` - deletes request