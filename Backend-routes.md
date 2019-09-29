**HTML**
* GET / StaticPagesController#root

**API Endpoints**
**users**
* GET /api/users - returns the user information
* POST /api/users - sign up

**session**
* POST /api/session - log in
* DELETE /api/session - log out

**servers**
* GET /api/servers - returns servers for logged in user
* POST /api/servers - creates a server
* PATCH /api/servers/:id - edits server's name
* DELETE /api/servers/:id - deletes a server

**channels**
* GET /api/channels - returns channels for a server - should this be nested under servers?
* POST /api/channels - creates a channel - should this be nested under servers?
* PATCH /api/channels/:id - edits channel's name
* DELETE /api/channels/:id - deletes a channel

**messages**
* GET /api/channels/messages - returns messages for a channel - nest if channels become nested
* POST /api/channels/messages - posts a message - nest if channels become nested
* PATCH /api/messages/:id - edits a message
* DELETE /api/messages/:id - deletes a message

**dms**
* GET /api/direct_messages - returns direct messages
* POST /api/direct_messages - posts a direct message
* PATCH /api/direct_messages/:id - edits a direct message
* DELETE /api/direct_messages/:id - deletes a direct message

