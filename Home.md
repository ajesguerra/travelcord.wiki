# Anonymous Functionality
1. Go to the login page.
1. Click the "continue without logging in" button.
1. Click on one of the events below the register button.
1. Here you can view the event, list of activities, and continue to view the suggestions by clicking on the activity name.
1. On the suggestion page, you can see the suggestions, but cannot add a suggestion, vote, or mark it as decided since you are not logged in and not part of the event.

# A user related to another user, e.g., a fan follows their favorite cricket player, a manager gives an employee a raise, an airbnb guest leaves a message for their host, etc.
### Following
1. Login as alice
1. Search for a user, such as "dan" and click the Find User button
1. Click the Follow link after the results are displayed.
1.  You will now that person in the following list.
### Inviting to an event
1. You can add other uses to events that you own. For alice, click on the "Trip to Japan"
1. Here you will see on the left a way to Add Users to this event.
1. Search for another user, like "dan".
1. Click on "Add to event"
1. You will now see that user added to the event in the box above.  
1. Now, go back and click on the "Trip to Philippines"
1. As alice, you see that bob is the owner.  Since bob is the owner, you cannot add users to this event.

# A user searches for list of domain objects that match a criteria, e.g., search for movies with a title, search for events around boston, search for restaurants near me, etc.
## Search for activity suggestions.
1. Click on an event, then an activity, like Dinner in the Trip to Philippines.
1. Now click on the plus icon in the top right of the Suggestion page to add a new suggestion
1. Type in a place, such as "mcdonalds"
1. You see the list of places that match the search criteria pulled from Google Places API.

# A user views details of a particular domain object listed in the search results, e.g., clicking on a particular movie displays more details of the movie, clicking on a particular restaurant displays more details for that restaurant, etc.
1. After completing the search for the place in the previous step, click on the "more details page".
1. This more details button creates a subsequent call to the Google Places API, using the id generated from the previous step, in order to get address, phone, rating, and details about how other people have rated it on google.

# A user views all domain objects related to the user, e.g., a critic sees all their movie reviews listed in their profile page, a buyer sees all orders and/or items listed in their profile page, etc.
1. After logging in, you see all the events that the user is a part of
1. After clicking an event, you see all activities the event has. You can also see the specific suggestion if one has been marked as decided.
1. After clicking on an activity, you see all the suggestions for that activity. Here you will see what users have voted for which suggestion (if any). 

# A user views all other users related to the user, e.g., a fan sees all their favorite football (soccer) players in their profile page, a social network user sees all other users they are following and sees users that are following them, etc.
1. Clicking on an event will see all other users as part of that event. 
1. Clicking on a list of suggestions for an activity, you can see who voted for which suggestion.

# A user related to a domain object, e.g., a user bookmarks their favorite book, a user creates a playlist, a buyer buys a product
1.  A user creates an event
1.  The owner (creator) of the event can update the event.
1.  The owner (creator) of the event can delete the event.
1.  A user is a a part of events they create, and events other people add them to.
1.  A user creates an activity
1.  A user updates an activity (name, description).
1.  A user deletes an activity.
1.  A user creates a suggestion.
1.  A user updates a suggestion.
1.  A user deletes a suggestion.
1.  A user votes for a suggestion
1.  A user unvotes for a suggestion
1.  A user marks a suggestion as decided.

# A domain object related to another domain object, e.g., add a song to a playlist, an order that contains several products, a recipe that contains several ingredients, etc.
1.  Events have activities
1.  Activities have suggestions
1.  Suggestions has votes
1.  Activities have a suggestion that is decided

# Admin functionality
1.  All functionality for this section will require you to log in as admin.
## View User
1. All users will be displayed upon logging in.
## Update
1. After logging in, click the Edit Account link.
1. Edit the details of the user (role must be MARKETER, ADMIN, or TRAVELER
1. Hit the check icon in the top right corner.
## Create
1. After logging in, click the Create Account button
1. The user created will be a traveler.
1. You can now log into this user, and edit it to change roles if desired.
## Delete
1. Hit the Delete Account link next to the users name
1. You can also hit the delete button when editing the user's account.

# Different Functionalities for different users
## Marketer
1.  A marketer creates a promotion
1.  A marketer deploys a promotion to all activities
1.  Every activity will now have this promotion listed in the suggestions page at the top
1.  Users can remove the promotions from the activity suggestions.
1.  A marketer can view analytics on the promotion
1.  Every time a user sees the promotion, the promotion view is increased by 1.
1.  When the marketer deploys the promotion, the marketer can see how many activities it went out to.