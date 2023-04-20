```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bob",
        email: "bob@gmail.com",
        passwordDigest: "[FILTERED]",
        sessionToken: "[FILTERED]"
      },
      2: {
        id: 2,
        username: "carl",
        email: "carl@gmail.com",
        passwordDigest: "[FILTERED]",
        sessionToken: "[FILTERED]"
      }
    },
    journals: {
      1: {
        id:1,
        journalIcon: "book",
        journalName: "task list",
        userId: 1,
        favorite: false,
        createdAt: YYMMDD,
        updatedAt: YYMMDD
      },
      2: {
        id:2,
        journalIcon: "calendar",
        journalName: "Upcoming Events",
        userId: 2,
        favorite: true,
        belongsToTeam: 1,
        createdAt: YYMMDD,
        updatedAt: YYMMDD 
      }
    },
    pages: {
      1: {
        id:1,
        journalId: 1,
        htmlContent: "[FILTERED]"
      },
      2: {
        id:2,
        journalId: 1,
        htmlContent: "[FILTERED]"
      },
      3: {
        id:3,
        journalId: 1,
        htmlContent: "[FILTERED]"
      }
    },
    teams: {
        1: { name: "XYZ Company" },
        2: { name: "ABC Group" }
      }
  },
  session: { currentUserId: 1 }
}
```