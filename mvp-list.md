#  MVP List

Splitsum, a Splitwise clone, is an application that makes it easy to split bills with friends and family.

### 1. Hosting on Heroku (01/18/2020)

### 2. New account creation, login, and guest/demo login (01/19/2018, 2 days)
- Users can sign up, sign in, log out.
- Users can use a demo login to try the site.
- Users can't use certain features without logging in (view dashboard, add friends, add expenses, add comments to expenses).
- Create landing page.
- "Recent Activity" will exist as a button on the page below "Dashboard" but will have no functionality for now. Consider for bonus later.

### 3. Friending (01/21/2020, 2 days)
- A side bar with a list of friends
  - Upon clicking on friend name, to display list of expenses between current user and friend.
  - User is then able to add an expense specific to user and friend
- Users can add a friend via entering a form in side bar. This form takes an email address. Upon sending off email, also adds the username to friends list immediately. 
  - Optional: include a "+ add" functionality on friend's list header with a pop-up box to enter email address.
- Users can remove friend button on friend's page (right side).
- Users able to see which friends have not confirmed friend request with "invite pending".
- (questions: handling email? send out?)


### 4. Expenses (01/26/2020, 3 days)
- Placeholder "Settle up" button with a pop-up upon clicking
- "Add an expense" functionality; pop-up with form with following fields:
  - friend name (either auto-fill or a drop down menu)
  - category (with associated icon; drop down fixed categories)
  - description 
  - amount
  - paid by who (button with drop down)
- "Add an expense" shows and works on dashboard page, all expenses page, as well as on individual friends page.
- Upon saving, to calculate and populate amount paid and amount owed for all users.
  - Updates dashboard, all, and individual friends pages.
- After saving, ability to edit expense item and update with new information. 
- Displays balance on right bar on each friend's page.

### 5. Transaction History (01/28/2020, 2 days)
- Create "All expenses" tab on side bar; upon clicking, displays current user's history of transactions.
- Dashboard calculates total amount user owes and amount owe to user by a list of friends names. 
- Each friends page shows history of transactions with friend
- With each listed expense, able to show details of expense when clicked. 
  - Shows details of users and amount owed.
  - Allows for adding of comments.
- Displays total balance on right bar in "All expenses" page.

### 6. Comments (01/29/2020, 1 day)
- In each expense detail, to display text box to post comment.
- User able to post comment to each expense, and have it populate in the expense details upon saving.
- Comment added can be viewed by other users listed in expense item.
- Ability to delete your own comments and not comments of friends.

### 7. Production README (01/29/2020, 0.5 days)

### Bonus 1. Groups
- User able to create group and add friends to group.
- Add group option in all "add an expense" forms.
- New category in the side bar, listing user's groups.
- Each group item shows a list of expenses associate with group. 
- Each group item displays users who are in the group in the right bar.

### Bonus 2. Fake "checkout"
- Assuming this is the "Settle up" button and functionality?
- Users able to record a cash payment.
  - Upon saving, updates amounts owed among users.
- Option to link to PayPal account to do transfers.

### Bonus 3. Integrating APIs
- Ideas for learning how to use external APIs: 
  - Option to  log-in using users' existing Facebook / Google / AppleID accounts. 
  - Using Yelp / Google API to tag restaurant locations where expense happened. Display map.
  - Using PayPal (Venmo?) / Stripe / Square(Cash app?) API to allow payments between users
  - Re-appropriate the idea of "groups" to become "gifts" where friends can come together to split the cost of a gift. Use Amazon API to bring in a gift item, and to split the cost evenly to all friends in the gift group. 




