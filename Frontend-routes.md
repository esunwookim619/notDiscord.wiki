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
  * ServerIndex 
    * ServerIndexItem
  * DirectMessagesIndex -how to break this down
  * FriendIndex
    * FriendIndexItem
* /channels/:serverId/:channelId
  * ChannelIndex
    * ChannelIndexItem
    * MessageIndex
      * MessageIndexItem
      * MessageForm

