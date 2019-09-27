**HTML**
* GET / StaticPagesController#root

**API Endpoints**
**users**
* GET /api/users - returns the user homepage
* SHOW /api/users/:id - shows the user homepage
* POST /api/users - sign up

**session**
* POST /api/session - log in
* DELETE /api/session - log out

**servers**
* GET /api/servers/:id - goes to a server
* POST /api/servers - creates a server
* DELETE /api/servers/:id - deletes a server

**channels**
* GET /api/channels/:id - goes to a channel
* POST /api/channels - creates a channel
* DELETE /api/channels/:id - deletes a channel

**messages**
* POST /api/channel/:id/messages - posts a message
