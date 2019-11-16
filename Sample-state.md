``` js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "noob_slayer",  
        messageIds: [1, 2, 3],
        server_memberships: [],
      },
      2: {
        id: 2,
        username: "best_league_player",
        messageIds: [],
        server_memberships: [1],
      },
      3: {
        id: 3,
        username: "best_ziggs_na",
        messageIds: [],
        server_memberships: [1],
      }
    },
    servers: {
      1: {
        id: 1,
        adminId: 1,
        serverName: "AppAcademy",
        channelIds: [1, 2],
        memberIds: [2, 3],
      },
      2: {
        id: 2, 
        adminId: 2,
        serverName: "da_league_server",
        channelIds: [3],
        memberIds: [],
      },
      3: {
        id: 3,
        adminId: 3,
        serverName: "no_noobz_allowed",
        channelIds: [4],
        memberIds: [],
      }
    },
    channels: {
      1: {
        id: 1,
        channelName: "#general",
        serverId: 1,
        messageIds: [1, 2, 3],
      },
      2: {
        id: 2,
        channelName: "#bootcamp",
        serverId: 1,
        messageIds: [],
      },
      3: {
        id: 3,
        channelName: "#general",
        serverId: 2,
        messageIds: [],
      },
      4: {
        id: 3,
        channelName: "#general",
        serverId: 3,
        messageIds: [],
      }
    },
    messages: {
      1: {
        id: 1,
        body: "hi",
        channelId: 1,
        authorId: 1,
      },
      2: {
        id: 2,
        body: "hi again",
        channelId: 1,
        authorId: 1,
      },
      3: {
        id: 3,
        body: "bye",
        channelId: 1,
        authorId: 1,
      }
    }
  }
  errors: {
    login: ["Cannot use that username", "Password is too short", "Invalid credentials"]
  },
  session: { currentUserId: 1},
  ui: { modal: null, loading: false }
}
```