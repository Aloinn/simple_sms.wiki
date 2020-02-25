# Socket.io Calls
Some available calls to the Socket.io server

## Chat Handler
- 'chat-start'
  - **creates a new 1-1 chat**
  - *takes another user's Mongoose ID as parameter*
  - checks database to see if chat exists between two users
  - if chat exists, load from it, otherwise create new empty chat
- 'chat-start-group'
  - **creates a group chat**
  - *takes an array list of user Mongoose IDs as parameter*
  - creates a new group chat regardless of whether or not one exists with identical people
  -
- 'chat-join-group'
- 'chat-send'

## User Handler
- 'user-connected'
- 'disconnect'

# Auth Handler
- 'login'
- 'register'
