#Grubs Routes

## Frontend Routes 

+ `/login`
+ `/signup`
+ `/` - homepage
+ `/businesses` - business search results page
+ `/businesses/:businessId` - business show page

## API Endpoints 

## `users`
+ `POST /api/users` - sign up

## `businesses`
+ `GET /api/businesses` - returns relevant businesses (filtered by `data/params`)
+ `GET /api/businesses/:id` - returns business 

## `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data/params`)
+ `GET /api/reviews/:id` - returns review 
+ `POST /api/review` - creates a review
+ `PATCH /api/review/:id` - edit a review
+ `DELETE /api/review/:id` - remove a review

## `session`
+ `POST /api/session` - login user
+ `DELETE /api/session` - logout user 
