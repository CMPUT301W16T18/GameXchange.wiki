Note: For all use case specifications links to the specific lines that the tests are on will be added when the test code is completed. For now, they just link to the page the test skeleton is on.  

## Games  
US 01.01.01 As an owner, I want to add a game to my list, each denoted with relevant information.

| Use case U01.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Add Game |
|Participating Actors | Owner| 
|Goal | Add a game to the library|
|Trigger|User touches add game button|
|Precondition|User is logged in|
|Postcondition|New game is added|
|Basic Flow||
|1|Touch add game button
|2|User Input desired entries
|3|User click Save, or Cancel to discard
|Exceptions||
|Qualities||
|Constraints|Game must be unique in library|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java) |
|Issues||  

US 01.02.01 As an owner, I want to view a list of all my games, and their descriptions and statuses.

| Use case U01.02.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View list of my games |
|Participating Actors | Owner| 
|Goal | Show list of all games, their descriptions, and statuses|
|Trigger|User selects my library button in hamburger menu|
|Precondition|user is logged on|
|Postcondition|Show list of games|
|Basic Flow||
|1| User logs in
|2| Opens hamburger menu and touches My Games
|3| Shows a list of your games
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

US 01.03.01 As an owner, I want to view one of my games, its description and status.

| Use case U01.03.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View detailed game information |
|Participating Actors | Owner| 
|Goal | Show game description and status|
|Trigger|User touches game in list of their games|
|Precondition|Logged on, in game library|
|Postcondition|show games description and status|
|Basic Flow||
|1|User clicks one game
|2|System opens the detailed game page
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/GameProfileViewActivityTest.java)|
|Issues||

US 01.04.01 As an owner, I want to edit a game in my list.

| Use case U01.04.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Edit game |
|Participating Actors | Owner| 
|Goal | Stored game information is edited|
|Trigger|User touches the edit game button|
|Precondition|User is Logged in, in their library of owned games and swipes left revealing the edit button|
|Postcondition|Edited information is saved on the database|
|Basic Flow||
|1| User touched Edit button within view game
|2| User can now edit fields
|3| User click Save to keep any changes
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/GameProfileEditActivityTest.java)|
|Issues||

US 01.05.01 As an owner, I want to delete a game from my list.


| Use case U01.05.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Delete a game from my library |
|Participating Actors | Owner| 
|Goal | Game is deleted from the database|
|Trigger| User touches delete button|
|Precondition|User is logged on, in their library and swipes right from my library on item.|
|Postcondition|Game is no longer in database|
|Basic Flow||
|1|User swipes left on a individual game
|2|User is prompted to delete the game
|3|User touches button to delete
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

##Status

US 02.01.01 As an owner or borrower, I want a game to have a status of one of: available, bidded, or borrowed.

| Use case U02.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View Status of game |
|Participating Actors |User| 
|Goal | Show status of game|
|Trigger|Any user opens the game list, or detailed game page|
|Precondition|User is viewing a list of games, or detailed game information|
|Postcondition|The status is shown|
|Basic Flow||
|1| Appears whenever currently in a game list view
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##User Profile

US 03.01.01 As a user, I want a profile with a unique username and my contact information.


| Use case U03.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Create user profile |
|Participating Actors | User| 
|Goal | Unique user account is created|
|Trigger|No previous account with that Email and User touches login button|
|Precondition|User is on Login page|
|Postcondition|New user is created|
|Basic Flow||
|1|User enters Email into login field
|2|User attempts to login
|3|If account does not exist take user to view that allows user to enter all information
|4|User touches save or cancel button
|Exceptions||
|3|User account already exists|
|3.1|Back to 1
|4|Required info missing|
|4.1|Back to 1
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 03.02.01 As a user, I want to edit the contact information in my profile.


| Use case U03.02.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Edit contact information |
|Participating Actors | User| 
|Goal | Contact information is changed|
|Trigger|Edit profile button|
|Precondition|On my account screen logged in|
|Postcondition|User account is changed|
|Basic Flow||
|1|User opens hamburger menu and touches My Account
|2|System opens Edit User view 
|3|User can change contact information
|4|User confirm or discard changes
|Exceptions|Invalid contact information|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/UserProfileEditActivityTest.java)|
|Issues||

US 03.03.01 As a user, I want to, when a username is presented, retrieve and show its relevant contact information.


| Use case U03.03.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Show user information |
|Participating Actors | User| 
|Goal | To show the selected users information|
|Trigger|When user name is touched|
|Precondition|Their is a username that is visible on screen|
|Postcondition|Show contact information for selected username|
|Basic Flow||
|1| Within a game view
|2| Touch button to show owner
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/UserProfileViewActivityTest.java)|
|Issues||

##Searching
US 04.01.01 As a borrower, I want to specify a set of keywords, and search for all games not currently borrowed whose description contains all the keywords.


| Use case U04.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Keyword game search |
|Participating Actors | Borrower| 
|Goal | Show list of games not borrowed matching list of keywords|
|Trigger|Search button is touched|
|Precondition|On search screen|
|Postcondition|List of games is presented|
|Basic Flow||
|1| Touch Search Icon from any list screen
|2| Enter search query "Available" + other key words
|3| Results shown in a list
|Exceptions||
|Qualities||
|Constraints|The games returned are not borrowed|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

US 04.02.01 As a borrower, I want search results to show each game not currently borrowed with its description, owner username, and status.


| Use case U04.02.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Search result format |
|Participating Actors | Borrower| 
|Goal | To show the description, owner name and status of the games in list|
|Trigger|The search results were returned|
|Precondition|A search was conducted|
|Postcondition|All relevant information is displayed|
|Basic Flow||
|1| Touch Search Icon from any list screen
|2| Enter search query "Available"
|3| Results shown in a list
|Exceptions||
|Qualities||
|Constraints|Games are not borrowed|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 04.03.01 As a borrower, I want to put a game on my watch list if it is not available to borrow.


| Use case U04.03.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Add game to Watchlist |
|Participating Actors | Borrower| 
|Goal | Add game to watchlist|
|Trigger|Click add to watchlist button|
|Precondition|Logged in, On detailed game information page|
|Postcondition|Game is on watchlist|
|Basic Flow||
|1|In a game view and the game is not available
|2|Touch add game to watch list
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

US 04.04.01 As a borrower, I want to be notified when a game on my watch list becomes available.


| Use case U04.04.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Game availability notification |
|Participating Actors | Borrower| 
|Goal | Notify borrower that game is available|
|Trigger|Game becomes available |
|Precondition|Game becomes available|
|Postcondition|User was notified based on preference|
|Basic Flow||
|1|On log in the app checks the watchlist
|2|If game now available notification will appear
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Bidding
US 05.01.01 As a borrower, I want to bid for an available game, with a monetary amount.


| Use case U05.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Bid for game with money |
|Participating Actors | Borrower| 
|Goal | Bid has been placed|
|Trigger|User touches submit button|
|Precondition|Logged in, Bid was entered|
|Postcondition|Bid was placed|
|Basic Flow||
|1| Touch a game you want to bid on
|2| If the game is available then touch bid
|3| Now allowed to place a bid
|Exceptions|Invalid bid|
|Qualities||
|Constraints|Range of available bids|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 05.02.01 As a borrower, I want to view a list of games I have bidded on that are pending, each game with its description, owner username, and my bid.


| Use case U05.02.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View Bids |
|Participating Actors | Borrower| 
|Goal | View list of games bidded on that are pending|
|Trigger||
|Precondition|Logged in, User is in the borrowed games screen|
|Postcondition|Borrower can see list of bids, each with user name, description and their bid|
|Basic Flow||
|1| Touch Hamburger Menu
|2| Touch My Bids
|3| Results will appear
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 05.03.01 As an owner, I want to be notified of a bid.


| Use case U05.03.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Notified of Bid |
|Participating Actors | Owner| 
|Goal | Notify Owner of bid|
|Trigger|Bid is placed|
|Precondition|Game exists to be bid on|
|Postcondition|Owner is notified by their preferred method|
|Basic Flow|
|1| Log into the app
|2| Notifications (If you have any) will appear in the notifications screen
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 05.04.01 As an owner, I want to view a list of my games with bids.


| Use case U05.04.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View a list of my games with bids |
|Participating Actors | Owner| 
|Goal | View list of games with bids|
|Trigger|In my games library|
|Precondition|Logged in, There are games in my library|
|Postcondition|Able to view bids on games|
|Basic Flow|
|1| Touch hamburger menu
|2| Touch My Games
|3| List of games with bids is displayed
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 05.05.01 As an owner, I want to view the bids on one of my games.


| Use case U05.05.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View bid history |
|Participating Actors | Owner| 
|Goal | To view the bid history of a single game|
|Trigger|Click the game|
|Precondition|Logged in, Owner is in detailed game information|
|Postcondition|Can view bid history|
|Basic Flow|
|1| Touch a game that you own
|2| Bids are displayed on the bottom of the page
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 05.06.01 As an owner, I want to accept a bid on one of my games, setting its status to borrowed. (Any other bids are declined.)


| Use case U05.06.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Accepting Bid |
|Participating Actors | Owner| 
|Goal | Accept certain bid and decline all others|
|Trigger|Accept bid button|
|Precondition|Logged in, Game has bid|
|Postcondition|The bid is accepted and the others are declined, item status is changed to borrowed|
|Basic Flow||
|1| Long press on a bid
|2| Touch Accept Bid
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 05.07.01 As an owner, I want to decline a bid on one of my games.


| Use case U05.07.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Decline Bid |
|Participating Actors | Owner| 
|Goal | Decline a bid|
|Trigger|Decline bid button|
|Precondition|Logged in, There is a bid on a game|
|Postcondition|The bid is declined and no longer shown|
|Basic Flow||
|1| Long press on a bid
|2| Touch Decline Bid
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Borrowing
US 06.01.01 As a borrower, I want to view a list of games I am borrowing, each game with its description and owner username.


| Use case U06.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View a list of games borrowed |
|Participating Actors | Borrower| 
|Goal | View a list of games borrowed|
|Trigger|touch borrowed games from hamburger menu|
|Precondition|Logged in|
|Postcondition|Able to view games in borrowed games list|
|Basic Flow||
|1|Open the hamburger menu
|2|Touch Borrowed Games
|3|List will now populate
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

US 06.02.01 As an owner, I want to view a list of my games being borrowed, each game with its description and borrower username.


| Use case U06.02.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View a list of games being borrowed |
|Participating Actors | Owner| 
|Goal | View list of games being borrowed|
|Trigger|Touch My games in Hamburger menu|
|Precondition|Logged in|
|Postcondition|borrowed-game list is shown|
|Basic Flow||
|1|Open Hamburger Menu
|2|Touch My Games
|3|List will now show your games and the status
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, will be shown categorically in my games list through filter. [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

##Returning
US 07.01.01 As an owner, I want to set a borrowed game to be available when it is returned.


| Use case U07.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Set Return status |
|Participating Actors | Owner| 
|Goal | Change game status to available|
|Trigger|status button was clicked|
|Precondition|Logged in, game is borrowed|
|Postcondition|Game is available|
|Basic Flow||
|1| Touch a game you own that is borrowed
|2| Touch Set Game to Returned
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Offline Behaviour
US 08.01.01 As an owner, I want to define new games while offline, and push the additions once I get connectivity.


| Use case U08.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Offline Declaration of Game |
|Participating Actors | Owner| 
|Goal | To push game to database|
|Trigger|Network connectivity|
|Precondition|Logged in, not connected to network|
|Postcondition|The game is pushed to the database|
|Basic Flow||
|1|User edits game information
|2|System caches changes
|3|System uploads to elastic search upon logging in with connectivity
|Exceptions||
|Qualities||
|Constraints|User data is lost before network connectivity is established|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Photographs
US 09.01.01 As an owner, I want to optionally attach a photograph to a game of mine.


| Use case U09.01.01 |  |
| -------------: | :------------------------------------------------- | 
|Use case name | Attach Photograph to Game |
|Participating Actors | Owner | 
|Goal | Add a picture to the game object |
|Trigger| Owner editing or creating a game |
|Precondition| Owner is in game edit screen |
|Postcondition| Picture is added to database and shown with item |
|Basic Flow||
|1|User click upload or edit image.
|2|User takes picture
|3|User confirm or discard change.
|Exceptions||
|Qualities||
|Constraints| picture is less than 65536 bytes |
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 09.02.01 As an owner, I want to delete any attached photograph for a game of mine.


| Use case U09.02.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Remove an attached photo |
|Participating Actors | Owner | 
|Goal | Remove an image from a game description |
|Trigger| Owner click delete photo |
|Precondition| In edit game screen |
|Postcondition| Image is no longer in the database associated with the game |
|Basic Flow||
|1| Within Edit game
|2| Touch Delete Picture
|Exceptions||
|Qualities||
|Constraints| |
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 09.03.01 As an owner or borrower, I want to view any attached photograph for a game.


| Use case U09.03.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | View an attached photo |
|Participating Actors | Any User | 
|Goal | View photo attached to an game |
|Trigger| User enters game detail screen|
|Precondition| User enters game detail screen |
|Postcondition|Photo is shown on screen |
|Basic Flow||
|1|User is in view game activity
|2|User can view image in the image view
|Exceptions||
|Qualities||
|Constraints| |
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 09.04.01 As a sys admin, I want each photograph to be under 65536 bytes in size.


| Use case U09.04.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Max Photo Size |
|Participating Actors | System Admin | 
|Goal | Limit photo size |
|Trigger| Photo is being uploaded |
|Precondition| Photo is attached |
|Postcondition| Photo is uploaded or rejected |
|Basic Flow||
|1|System check image size
|2|System upload the image if the size is acceptable, or reject.
|Exceptions|Photo is too large|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Location
US 10.01.01 As an borrower, I want to specify a geo location on a map of where to receive a game when my bid is accepted.


| Use case U10.01.01 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Specify Trading Location |
|Participating Actors | Borrower | 
|Goal | Specify a geo location on a map to trade |
|Trigger|Borrower touch specify trade location button|
|Precondition|The potential borrower makes a bid|
|Postcondition|Trading location will be addressed|
|Basic Flow||
|1|System prompt user choose the location
|2|Google place picker appears
|3|User chooses a location
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

US 10.02.01 As a owner, I want to view the geo location of where to receive a game I will be lending.


| Use case U10.01.02 | |
| -------------: | :------------------------------------------------- | 
|Use case name | Get Trading Location |
|Participating Actors | Owner | 
|Goal | Show the trading location where the owner specified to the owner |
|Trigger|Owner touch show trading location|
|Precondition|The borrower has specified the trading location|
|Postcondition|The owner can see the trading location|
|Basic Flow||
|1|The trading location is shown to the borrower in google maps after touching show location
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||