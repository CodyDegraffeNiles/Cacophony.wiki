# Sample State
```javascript 
  { entities: {
    users: {
      1: {
        id: 1,
        username: "War Koala",
        email: "sleepyKoala@gmail.com"
        numberTag: "#6050",
        online: "online",
      },
      2: {
        id: 2,
        username: "The Caveman"
        email: "stoneage@aol.com",
        numberTag: "#3155"
        online: "offline"
      }
    },
    servers: {
      5: {
        id: 5,
        owner_id: 1,  
        name: "Koalas Unite",
        public: true     
      },
      74: {
        id: 74,
        owner_id: 2,
        name: "Safe Cave",
        public: false
      }
    },
    channels: {
        212: {
           id: 212, 
           server_id: 74,
           name: "Fire Starting Tips"
        },
       122: {
           id: 122,
           server_id: 5,  
           name: "Sleeping Aids"
            }
    },
    messages:{
       63: {
           id: 63, 
           channel_id: 212,
           author_id:  2, 
           body: "Use Flint!"
           parent_message_id: null;
       },
      64: {
         id: 64,
         channel_id: 212, 
         author_id: 5,
         body: "Thank You!",
         parent_message_id: 63
        }
    },
    dm_messages: {
          12: {
           id: 12, 
           dm_server_id: 67,
           author_id:  2, 
           body: "Want to play a game of League?"
           parent_message_id: null;
          },
          13: {
           id: 13, 
           dm_server_id: 67,
           author_id:  5, 
           body: "For sure"
           parent_message_id: 12;
       },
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
}