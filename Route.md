### HTML
* `GET / - StaticPagesController#root`

### Users
* `POST / - /api/user` - sign up user
* `GET / - /api/user/:id` - get current user info

### Session
* `POST / - /api/session` - sign in user
* `DELETE / - /api/session` - log out user

### Messages
* `GET / - /api/messages` - get messages for channel/group
* `POST / - /api/messages` - create new message
* `PATCH / - /api/messages/:id` - edit messages

### Channels
* `GET / - /api/channels/:id` - get channel info and messages
* `POST / - /api/channels` - create channel
* `PATCH / - /api/channels/:id` - edit channel
* `DELETE / - /api/channels/:id` - delete channel

### Groups
* `GET / - /api/groups/:id` - get group info and messages
* `POST / - /api/groups` - create new group

### Subscriptions
* `POST / - api/subscriptions` - subscribe a user to channel or group
* `DELETE / - api/subscriptions/:id` - unsubscribe user from channel or group