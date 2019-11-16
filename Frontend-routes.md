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

* /channels/@me  
  * DirectMessagesIndex -how to break this down
  * FriendIndex
    * FriendIndexItem
* /channels/:serverId/:channelId
  * ServerIndex 
    * ServerIndexItem
  * ChannelIndex
    * ChannelIndexItem
    * MessageIndex
      * MessageIndexItem
      * MessageForm

