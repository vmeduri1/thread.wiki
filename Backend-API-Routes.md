# Session

### `api/login`
- **POST** - Creates an existing user's session (`/login`)

### `api/logout`
- **DELETE** - Deletes the current user's session (`/logout`)

### `api/sign-up`
- **POST** - Creates a new user's session (`/sign-up`)

# Users
### `api/users`
- **POST** - Creates a user

### `/`
- **GET** - Gets a list of potential matches (`/`) from a query of the friends table

### `/profile`
- **GET** - Gets a user's profile (`/profile`)
- **PUT** - Allows a user go update their profile 

### `/matches`
- **GET** - Queries for a user's matches (`/matches`)
- **POST** - Creates a new match between two users 
- **PUT** - Updates if the users have seen each other or not

### `/messages`
- **GET** - Allows a user to view their messages with another user (`/messages`)
- **POST** - Allows a user to post/create a new message
- **DELETE** - Allows a user to delete a new message

### `/friends`
- **POST** - Adds a friend to a user's friends list (`/friends`) 
