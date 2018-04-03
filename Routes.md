## alrightCupid Routes

## Frontend Routes

+ /login
+ /signup
+ /home - homepage
+ /profile - current user's profile
+ /users/:userId - user profile

___

## API Endpoints

# session

 + DELETE /api/session
 + POST /api/session

# users

 + GET /api/users - returns the user information from the "user search" feature
 + POST /api/users - sign up

# messages

 + GET /api/messages - returns relevant messages (filtered by data/params)
 + GET /api/messages/:id - returns a message id
 + POST /api/messages - creates a new message
 + DELETE /api/messages/:id - deletes a message thread

# responses 

 + POST /api/responses - add response for any question