# Sample State
```javascript 
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "War Koala",
        email: "sleepyKoala@gmail.com",
        numberTag: "#6050",
        online: "online",
      },
      2: {
        id: 2,
        username: "The Caveman",
        email: "stoneage@aol.com",
        numberTag: "#3155",
        online: "offline"
      }
    },
    servers: {
      5: {
        id: 5,
        ownerId: 1,  
        name: "Koalas Unite",
        public: true     
      },
      74: {
        id: 74,
        ownerId: 2,
        name: "Safe Cave",
        public: false
      }
    },
    channels: {
      212: {
          id: 212, 
          serverId: 74,
          name: "Fire Starting Tips"
        },
      122: {
          id: 122,
          serverId: 5,  
          name: "Sleeping Aids"
            }
    },
    messages:{
      63: {
          id: 63, 
          channelId: 212,
          authorId:  2, 
          body: "Use Flint!",
          parentMessageId: null
      },
      64: {
        id: 64,
        channelId: 212, 
        authorId: 5,
        body: "Thank You!",
        parent_message_id: 63
        }
    },
    severMemerships: {
      2:{
        id: 2,
        member_id: 1,
        server_id: 74
      },
      32: {
        id: 32,
        member: 12,
        server_id: 23
      }
    },
    dmServers: {
      14: {
        id: 14,
        ownerId: 1,  
      },
      74: {
        id: 74,
        ownerId: 2,
      }
    },
    dmMessages: {
      12: {
        id: 12, 
        dmServerId: 67,
        authorId:  2, 
        body: "Want to play a game of League?",
        parentMessageId: null
      },
      13: {
        id: 13, 
        dmServerId: 67,
        authorId:  5, 
        body: "For sure",
        parentMessageId: 12
      },
    },
    dmMemberships: {
      5: {
        id: 5,
        member_id: 5,
        dmServerID: 14,
      }
    },
    friendships: {
      1:{
        userId: 1,
        friendId: 2,
        status: true
      }

    }
  },
  ui: {
    loading: true/false,
    spinningIcon: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    messageForm: ["Message body cannot be blank"],
    dmMessageForm: ["Message body cannot be blank"],
    severForm: ["Server name cannot be blank"],
    friendshipForm: ["User does not exist"]
  },
  session: { currentUserId: 2 }
} ``` 