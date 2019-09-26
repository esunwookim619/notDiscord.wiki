``` js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "noob_slayer",  
        messageIds: [1, 2, 3],
      },
      2: {
        id: 2,
        username: "best_league_player",
        messageIds: [],
      },
      3: {
        id: 3,
        username: "best_ziggs_na",
        messageIds: [],
      }
    },
    servers: {
      1: {
        id: 1,
        admin_id: 1,
        server_name: "AppAcademy",
      },
      2: {
        id: 2, 
        admin_id: 2,
        server_name: "da_league_server",
      },
      3: {
        id: 3,
        admin_id: 3,
        server_name: "no_noobz_allowed",
      }
    },
    serverMemberships: {
      1: {
        id: 1,
        server_id: 1,
        member_id: 2,
      },
      2: {
        id: 2,
        server_id: 1,
        member_id: 3,
      }
    },
    channels: {
      1: {
        id: 1,
        channel_name: "#general",
        server_id: 1,
      },
      2: {
        id: 2,
        channel_name: "#bootcamp",
        server_id: 1,
      },
      3: {
        id: 3,
        channel_name: "#general",
        server_id: 2,
      },
      4: {
        id: 3,
        channel_name: "#general",
        server_id: 3,
      }
    },
    messages: {
      1: {
        id: 1,
        body: "hi",
        channel_id: 1,
        author_id: 1,
      },
      2: {
        id: 2,
        body: "hi again",
        channel_id: 1,
        author_id: 1,
      },
      3: {
        id: 3,
        body: "bye",
        channel_id: 1,
        author_id: 1,
      }
    }
  }
  errors: {
    login: ["Cannot use that username", "Password is too short", "Invalid credentials"]
  },
  session: { currentUserId: 1}
}
```