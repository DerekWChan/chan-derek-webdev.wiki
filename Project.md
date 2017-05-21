My project seeks to create a lightweight and responsive deck builder for players of the game Hearthstone. Many of the current deck builders available today are either designed strictly for the desktop or mobile -- the latter usually being a dedicated app stored in the device's memory. To solve this, I will create a web app that is friendly for all form factors, allowing a seamless and consistent experience across all screen sizes so any player can take their theorycrafting on-the-go. Since users will be able to save their decklists to go back to and edit at any time, there will be an option for decklists to be made public for other users to view. The web app will draw upon the (unofficial) Hearthstone API (http://hearthstoneapi.com/) to satisfy its data requirements. 

Users:
* Guest - A user who does not have an authenticated account. Guests can create, edit, and delete a Deck, but cannot save it for later review. Guests can search and view the decks of registered users (Members and Administrators). The goal of the Guest is to be able to theorycraft decks conveniently, but do not feel that they need to save their decks or be able to interact with other users. 
* Member/Registered/Authenticated - A user who has registered an account. Members can create, edit, delete and save a Deck. Members can search and view the decks of other registered users. A member may be able to copy, share, upvote, or comment on other user's decks. The goal of the Member is the same as the Guest, but they also want to have a profile and to save a collection of decks. A Member may also want to partake in the community by interacting with other registered users.
* Administrator - The administrator has all the functions of a member. They can also edit and delete the decks or profiles of other users, but not other administrators. The goal of the Administrator is the same as the Member, but they are also responsible for the maintenance of the application's domain objects and of the other users, mainly Members. 

Domain Objects:
* User - Users are individuals that utilize the application. At the most basic level, they can create, edit, and delete Decks. Users can also view the Decks of other users or browse a catalog of Cards. Members and Administrators are allowed greater privileges, as detailed above.
* Profile - All Users (besides Guests) will have a Profile that they can customize and save Deck lists to. A User may only have one Profile and each Profile may have many Decks. Profiles may contain information such as a picture, date of registration, or deck collection. 
* Deck - A Deck is a list of Cards. Hearthstone is played with Decks that contain strictly thirty Cards. A User will be able to save and modify their Deck. Other tentative functions that a User may be able to do is copying, sharing, upvoting, or commenting on Decks. Decks may have properties like class, archetype, and date of creation or edit. A User can search for decks based off these traits.
* Card - A Card is the basic gameplay unit of the game Hearthstone. Cards make up the Decks which Users are able to create and edit in this application. Cards have many properties, a few of the important ones being: cost, attack, health, and ability. These properties may allow Users to filter Decks based off whether or not the Deck contains a certain Card. 


For each human user, list at least 3 goals the user could accomplish using your Website

For each human user, list at least 2 relations with other users

For each human user, list at least 2 relations with domain objects

For each domain object, list at least 2 relations with other domain objects