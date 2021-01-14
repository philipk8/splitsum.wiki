```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        name: "Michael Che",
        email: "michael-che@zmail.com",
      },
      2: {
        id: 2,
        name: "Kate McKinnon",
        email: "kate-mckinnon@zmail.com",
      },
      3: {
        id: 3,
        name: "Colin Jost",
        email: "colin-jost@zmail.com",
      }
    },
    friendships: {
      10: {
        id: 10,
        user_id: 1,
        friend_id: 3,
        invite_confirmed: false,
      },
      11: {
        id: 11,
        user_id: 1,
        friend_id: 2,
        invite_confirmed: true,
      },
      15: {
        id: 15,
        user_id: 3,
        friend_id: 2,
        invite_confirmed: true,
      }
    },
    expenses_details: {
      7: {
        id: 7,
        category: "utilities",
        description: "utilities for month of december",
        notes: "placeholder notes",
        amount: 100.00,
      },
      13: {
        id: 13,
        category: "rent",
        description: "rent for month of march",
        notes: "placeholder notes",
        amount: 5500,
      },
      20: {
        id: 20,
        category: "food and beverage",
        description: "birthday dinner for Kate",
        notes: "placeholder notes",
        amount: 120,
      },
    },
    expenses_groups: {
      1: {
        id: 1
        expense_id: 20,
        author_id: 1
        expense_friend_id: 3
        paid_by_id: 1 
        // michael and colin bought dinner for kate
      },
      21: {
        id: 21,
        expense_id: 13,
        author_id: 2
        expense_friend_id: 1
        paid_by_id: 2 
      },
      22: {
        id: 22,
        expense_id: 13,
        author_id: 2
        expense_friend_id: 3
        paid_by_id: 2 
      },
      // kate, michael and colin live together. kate paid for rent first.
    },
    comments: {
      30: {
        id: 30
        expense_id: 20,
        commenter_id: 3,
        body: "will pay you back for kates birthday dinner!"
      }, // colin will pay michael back
      31: {
        id: 31
        expense_id: 13,
        commenter_id: 3,
        body: "thanks for paying our rent first!"
      }
      // colin thanks kate for paying rent first
    }
  },

  ui: {
    modal: true/false
  },
  errors: {
    login: ["Invalid username/password combination", "Please enter a password that's at least 6 characters long"],
    expense: ["Amount cannot be left blank", "Negative values are not allowed"],
  },
  session: { currentUserId: 20}
}
```