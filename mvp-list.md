#  MVP List

Splitsum, a Splitwise clone, is an application that makes it easy to split bills with friends and family.

### 1. Hosting on Heroku (01/18/2020)

### 2. New account creation, login, and guest/demo login (01/19/2018, 2 days)
- Users can sign up, sign in, log out.
- Users can use a demo login to try the site.
- Users can't use certain features without logging in (view dashboard, add friends, add expenses, add comments to expenses).
- Create landing page.

### 3. Friending (01/21/2020, 2 days)
- A side bar with a list of friends
  - Upon clicking on friend name, to display list of expenses between current user and friend.
  - User is then able to add an expense specific to user and friend
- Users can add a friend via entering a form in side bar. This form takes an email address. Upon sending off email, also adds the username to friends list immediately. 
  - Optional: include a "+ add" functionality on friend's list header with a pop-up box to enter email address.
- Users can remove friend button on friend's page (right side).
- Users able to see which friends have not confirmed friend request with "invite pending".
- (questions: handling email? send out?)


### 4. Expenses (01/29/2020, 2 days)
- Placeholder "Settle up" button with a pop-up upon clicking
- "Add an expense" functionality; pop-up with form with following fields:
  - friend name (either auto-fill or a drop down menu)
  - category (with associated icon; drop down fixed categories)
  - description 
  - amount
  - paid by who (button with drop down)
  - split method (default equally) 
- "Add an expense" shows and works on dashboard page, all expenses page, as well as on individual friends page.
- Upon saving, to calculate and populate amount paid and amount owed for all users.
  - updates dashboard, all, and individual friends pages.
- After saving, ability to edit expense item and update with new information. 

### 5. Transaction History (01/29/2020, 2 day)
- Create "All expenses" tab on side bar; upon clicking, displays current user's history of transactions.
- Dashboard calculates total amount user owes and amount owe to user by a list of friends names. 
- Each friends page shows history of transactions with friend
- With each listed expense, able to show details of expense when clicked. 
  - Shows details of users and amount owed.
  - Allows for adding of comments.

### 6. Comments (01/29/2020, 1 day)
- In each expense detail, to display text box to post comment.
- User able to post comment to each expense, and have it populate in the expense details upon saving.
- Comment added can be viewed by other users listed in expense item.
- Ability to delete your own comments and not comments of friends.

### 7. Production README (01/29/2020, 0.5 days)

### Bonus 1. Groups
  + Users can search for other users through text to see that user's profile

### Bonus 2. Fake "checkout"
- Assuming this is the "Settle up" button and functionality?
- 

