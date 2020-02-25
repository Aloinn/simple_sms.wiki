# Socket.io Calls
Some available calls to the Socket.io server

## Chat Handler
- 'chat-start'
  - **creates a new 1-1 chat**
  - *takes another user's Mongoose ID as parameter*
  - checks database to see if chat exists between two users
  - if chat exists, load from it, otherwise create new empty chat
  - sends the room as a response

- 'chat-start-group'
  - **creates a group chat**
  - *takes an array list of user Mongoose IDs as parameter*
  - creates a new group chat regardless of whether or not one exists with identical people
  - connects all users to group chat
  - sends the room as a response

- 'chat-join-group'
  - **joins a group chat**
  - *takes the Mongoose ID for chat as parameter*
  - connects the user to the live group chat room
  - sends the room as a response

- 'chat-send'
  - **send a chat to the channel**
  - *takes parameter of content, type of content, and receiving room's identifier*
  - the message is added to the room's 'Messages' array list
  - all users in the room are updated of the new message

## User Handler
- 'user-connected'
  - **adds entry to the list of connected sockets**
  - *takes the Mongoose ID for user and username as parameters*
  - id is added to list (object) of connected sockets with name and Mongoose user ID
  - all users are updated of this new connection

- 'disconnect'
  - **when a user disconnects abruptly from the service**
  - removes the user from their room if they were in one
  - updates users in said room
  - updates all users that user has left (general)
  - delete all associated information with said user

## Auth Handler
- 'login'
  - **user login call point**
  - *takes data object as parameter {username, password, csrf_key}*
  - password is verified by hashing and then being compared to the password that is hashed and stored on the database
  - returns the user with a jsonwebtoken if successfully authenticated
  - also makes the user to submit a user-connected request

- 'register'
  - **user register call point**
  - *takes a data object as parameter {username, password, csrf_key}*
  - if username is unique, create a new User mongoose model.
  - on successful registration, returns the user with a jsonwebtoken
  - also makes the user to submit a user-connected request