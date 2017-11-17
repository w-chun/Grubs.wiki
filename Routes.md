#Grubs Routes

## Frontend Routes 

+ `/login`
+ `/signup`
+ `/` - homepage
+ `/businesses/new` - creates a business
+ `/businesses/:businessId` - business show page
+ `/businesses/:businessId/edit` - update a business

## API Endpoints 

## `users`
+ `POST /api/users` - sign up

## `businesses`
+ `GET /api/businesses` - returns relevant businesses (filtered by `data/params`)
+ `GET /api/businesses/:id` - returns business 
+ `POST /api/businesses` - creates a business
+ `PATCH /api/businesses/:id` - edit a business

## `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data/params`)
+ `GET /api/reviews/:id` - returns review 
+ `POST /api/review` - creates a review
+ `PATCH /api/review/:id` - edit a review
+ `DELETE /api/review/:id` - remove a review


