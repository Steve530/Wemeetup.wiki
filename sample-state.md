```js
{
  entities: {
    events: {
      1: {
        id: 1,
        body: "together we go far",
        groupId: 11
      },
      2: {
        id: 2,
        body: "together we go fun",
        groupId: 25
      },
      3: {
        id: 3,
        body: "this is how we do it",
        groupId: 11
      }
    },
    users: {
      11: {
        id: 11,
        username: "blue_macaw"
        
      },
      25: {
        id: 25,
        username: "blue_toucan"
      }
    },
    follows: {
      10: {
        userId: 11,
        eventId: 1
      },
      11: {
        userId: 15,
        eventId: 21
      },
    }
 groups: {
      11: {
        id: 111,
        groupName: "SF hikers"
        
      },
      25: {
        id: 215,
        groupName: "SF Bballers"
      }
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    eventForm: ["Event body cannot be blank"],
  },
  session: { currentUserId: 25 }
}
```