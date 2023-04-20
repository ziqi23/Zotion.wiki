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
        journalHtml: "[FILTERED]",
        journalCss: "[FILTERED]"    
      },
      2: {
        id:2,
        journalIcon: "calendar",
        journalName: "Upcoming Events",
        journalHtml: "[FILTERED]",
        journalCss: "[FILTERED]"    
      }
    },
    pages: {
      1: {
        id:1,
        journalId: 1,
        htmlContent: "[FILTERED]",
        cssContent: "[FILTERED]"
      },
      2: {
        id:2,
        journalId: 1,
        htmlContent: "[FILTERED]",
        cssContent: "[FILTERED]"
      },
      3: {
        id:3,
        journalId: 1,
        htmlContent: "[FILTERED]",
        cssContent: "[FILTERED]"
      }
    },
    userJournals: {
      1: {
        id: 1, 
        userId: 1,
        journalId: 1,
        favorite: false
      },
      2: {
        id: 2, 
        userId: 1,
        journalId: 2,
        favorite: true
      }
    }
  },
  session: { currentUserId: 1 }
}
```