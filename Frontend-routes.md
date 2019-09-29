* Root
  * App
    * NavBar
    * (defined below)
    * Footer

* /
  * Splash
* /login
  * SessionForm
* /signup
  * SessionForm

/channels/@me - shows friends, and direct messages - is ServerIndex permanently active? (put in every url?)

* /channels/@me/:userId    - discord shows/channels/... when clicking on a server
  * ServerIndex - clicking on a server adds two ID's
    * ServerIndexItem
  * DirectMessagesIndex -how to break this down
* /channels/:serverId/:channelId
  * ChannelIndex
    * ChannelIndexItem
    * MessageIndex
      * MessageIndexItem
      * MessageForm

