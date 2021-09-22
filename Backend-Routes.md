# HTML
+ `GET/` `StaticPagesController#root`

# API Endpoints

###  `users`

+ `GET /api/users` - returns user account information and their booked listing
+ `POST /api/users` - sign up
 
### `session`

+ `POST /api/session` -log in
+ `DELETE /api/session` -log out

### `listing`

+ `GET /api/listings` - returns relevant listings (filtered by `data/params`
+ `GET /api/listings/:id` - returns listing
+ `POST /api/listings` - creates a listing
+ `PATCH /api/listings/:id` - edit a listing
+ `DELETE /api/listings/:id` - delete a listing

### `Reviews`
+ `GET /api/reviews` - returns relevant listing(filtered by `data/params`)
+ `POST /api/reviews` - creates a listing
+ `PATCH /api/reviews/:id` - edit a listing
+ `DELETE /api/reviews/:id` - delete a listing
 