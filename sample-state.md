```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "bob",
        email: "bob@gmail.com",
        password_digest: "[FILTERED]",
        session_token: "[FILTERED]"
      },
      2: {
        id: 2,
        username: "carl",
        email: "carl@gmail.com",
        password_digest: "[FILTERED]",
        session_token: "[FILTERED]"
      }
    },
    journals: {
      1: {
        id:1,
        journal_icon: "book",
        journal_name: "task list",
        journal_html: "[FILTERED]",
        journal_css: "[FILTERED]"    
      },
      2: {
        id:2,
        journal_icon: "calendar",
        journal_name: "Upcoming Events",
        journal_html: "[FILTERED]",
        journal_css: "[FILTERED]"    
      }
    },
    pages: {
      1: {
        id:1,
        journal_id: 1,
        html_content: "[FILTERED]",
        css_content: "[FILTERED]"
      },
      2: {
        id:2,
        journal_id: 1,
        html_content: "[FILTERED]",
        css_content: "[FILTERED]"
      },
      3: {
        id:3,
        journal_id: 1,
        html_content: "[FILTERED]",
        css_content: "[FILTERED]"
      }
    },
    user_journals: {
      1: {
        id: 1, 
        user_id: 1,
        journal_id: 1,
        favorite: false
      },
      2: {
        id: 2, 
        user_id: 1,
        journal_id: 2,
        favorite: true
      }
    }
  },
  session: { current_user_id: 1 }
}
```