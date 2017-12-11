## Description: Problem and Solution
Group activities and trips are always fun.  Planning and deciding on what to do or where to go aren’t.  If you have ever been in an unfamiliar place with a group of friends and need to decide on something simple like a place to eat, you always have to hack around together several different apps. You email or text to open up the conversation, suggest a place to the group, everyone individually googles it (or uses Yelp, or Tripadvisor, or something else) and only a few people give it the thumbs up or down before, not surprisingly, other suggestions get proposed.  Coming to a consensus only gets more complicated when the group is bigger.  Even if you are planning this in advance, you are often left with an communication threads that take forever to scroll through.  Additionally, when you are on the trip, everyone is compelled to take photos with each of their phones, leaving the group with multiple versions.

This web app stitches all of those problems you have and resolve in disparate ways by bringing it all together. Invite friends to a group.  Each group can have different events, such as a dinner or activity that people can suggest in a clean manner that is prime for upvoting and downvoting.  For example, when people suggest a dinner destination, friends can click to go directly to the restaurant review to ultimately vote yay or nay.  The leader(s) of the group can ultimately mark the highest voted restaurant as “decided” and everyone can go on their merry way. Before sharing with the rest of the world, everyone can upload their photos and similar ones will be grouped together for easier filtering and deleting of duplicates. With this web app, decisions can be made quicker and easier as a group, so you can focus less on logistics and more on your events.

### Domain Objects
Group of Friends
Event
Business
Photos

### Human Users
Any person that needs to make decisions with a group.
Businesses, to promote their place as a potential suggestion.
Trip Planners, to pre-populate and curate suggestions based on a destination.

### Goals For Each Human User
Person
Make a suggestion
Make a decision/flag a suggestion as decided
Vote on suggestions
Business
Advertise your place of business (sponsored suggestion)
Analyze if your place was suggested, competition, and ultimate decisions.
Offer promotions
Trip Planners
Pre-select a suggested itinerary for a destination
Maintain a profile for people to view
Take requests for one specific suggestion (similar to a concierge) 

### Relations
A person suggests a business for an event.
A person uses trip planners’ itineraries.
A person asks a trip planner for a suggestion.
A business advertises to a user.
A business provides a promotion to a user.
A trip planner provides a suggestion to a person.
A trip planner receives a request for a suggestion for a person.
A trip planner builds events for a person or group of friends
A person uploads a photo
A person is a part of many groups of friends
A group of friends have many person(s)
A photo is for an event
An event can have a business
A group of friends take part in an event
