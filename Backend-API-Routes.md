# Session

### `api/login`
- **POST** - Creates an existing user's session (`/login`)

### `api/logout`
- **DELETE** - Deletes the current user's session (`/logout`)

### `api/sign-up`
- **POST** - Creates a new user's session (`/sign-up`)

# Users
### `api/users`
- **GET** - Gets all users on the app
- **POST** - Creates a user

### `/profile`
- **GET** - `/api/profile` - Gets a user's profile (`/profile`)
- **PUT** - `/api/profile/:id` - Allows a user go update their profile 

### `/matches`
- **GET** - `/api/matches` - Queries for a user's matches (`/matches`)
- **POST** - `/api/matches` - Creates a new match between two users 
- **PUT** - `/api/matches/:id` - Updates if the users have seen each other or not

### `/messages`
- **GET** `/api/messages` - Allows a user to view their messages with another user (`/messages`)
- **POST** `/api/messages` - Allows a user to post/create a new message
- **DELETE** `/api/messages/:id` - Allows a user to delete a new message

### `/friends`
- **POST** - `/api/friends` - Adds a friend to a user's friends list (`/friends`)
