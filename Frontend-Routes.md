## Frontend Routes

**Note (left here as I think this page will be reviewed next): I changed my table names to `expenses_details` and `expenses_groups` as I think it reflects its information better. No change in columns and column names. I intend to then join both tables as needed to get a combined [AS `expenses`] table to get most of the information I need in this app. 

Our components are organized as follows:
- `Root`
  - `App`
    - `NavBar` [a logo and the user icon with login and logout functions]
    - `LeftBar` [persists when logged-in; most of the navigation controls here]
      - `FriendsIndex` [list of friends added by current user]
      - `UsersIndex` [for the search box]
    - `RightBar` [persists when logged-in; sum of balance; display remove button when on users' page]
    - `AddExpense` [modal functionality via a "Add Expense" button that persists on all pages when logged in]
      - `FriendsIndex`[list of friends to pick from]
      - `AddExpenseNotes` [notes tied to expense item]
    - (main component goes here)
    - [no footer except for the `Feedback` pop-up in the bottom left corner; considering to leave out this functionality]

Main component: 

- `/`
  - [landing page if not logged in]
  - `Splash` 
- `/dashboard`
  - [landing page if logged in]
  - `UserSummary`[like a user profile; a summary of their owings]
- `/signup`
  - `SignupForm`
- `/login`
  - `LoginForm`
- `/all`
  - `ExpensesIndex`
    - `ExpensesIndexItem`
      - `CommentsIndex`
        - `CommentsIndexItem`
- `/friends/:id`
  - `ExpensesIndex`
    - `ExpensesIndexItem`
      - `CommentsIndex`
        - `CommentsIndexItem` 


