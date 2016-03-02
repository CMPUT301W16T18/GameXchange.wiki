Note: For all use case specifications links to the specific lines that the tests are on will be added when the test code is completed. For now, they just link to the page the test skeleton is on.  

## Games  

| Use case U01.01.01 | |
| ----- | ----- |
|Use case name | Add Game |
|Participating Actors | Owner| 
|Goal | Add a game to the library|
|Trigger|User touches add game button|
|Precondition|User is logged in|
|Postcondition|New game is added|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints|Game must be unique in library|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java) |
|Issues||  

| Use case U01.02.01 | |
| ----- | ----- |
|Use case name | View list of my games |
|Participating Actors | Owner| 
|Goal | Show list of all games, their descriptions, and statuses|
|Trigger|User selects my library button in hamburger menu|
|Precondition|user is logged on|
|Postcondition|Show list of games|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

| Use case U01.03.01 | |
| ----- | ----- |
|Use case name | View detailed game information |
|Participating Actors | Owner| 
|Goal | Show game description and status|
|Trigger|User touches game in list of their games|
|Precondition|Logged on, in game library|
|Postcondition|show games description and status|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/GameProfileViewActivityTest.java)|
|Issues||

| Use case U01.04.01 | |
| ----- | ----- |
|Use case name | Edit game |
|Participating Actors | Owner| 
|Goal | Stored game information is edited|
|Trigger|User touches the edit game button|
|Precondition|User is Logged in, in their library of owned games and swipes left revealing the edit button|
|Postcondition|Edited information is saved on the database|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/GameProfileEditActivityTest.java)|
|Issues||

| Use case U01.05.01 | |
| ----- | ----- |
|Use case name | Delete a game from my library |
|Participating Actors | Owner| 
|Goal | Game is deleted from the database|
|Trigger| User touches delete button|
|Precondition|User is logged on, in their library and swipes right from my library on item.|
|Postcondition|Game is no longer in database|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

##Status

| Use case U02.01.01 | |
| ----- | ----- |
|Use case name | View Status of game |
|Participating Actors |User| 
|Goal | Show status of game|
|Trigger||
|Precondition|User is viewing a list of games, or detailed game information|
|Postcondition||
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##User Profile

| Use case U03.01.01 | |
| ----- | ----- |
|Use case name | Create user profile |
|Participating Actors | User| 
|Goal | Unique user account is created|
|Trigger|Create account button is touched|
|Precondition|User is on Login page|
|Postcondition|New user is created|
|Basic Flow||
|Exceptions|User account already exists|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U03.02.01 | |
| ----- | ----- |
|Use case name | Edit contact information |
|Participating Actors | User| 
|Goal | Contact information is changed|
|Trigger|Edit profile button|
|Precondition|On my account screen logged in|
|Postcondition|User account is changed|
|Basic Flow||
|Exceptions|Invalid contact information|
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/UserProfileEditActivityTest.java)|
|Issues||

| Use case U03.03.01 | |
| ----- | ----- |
|Use case name | Show user information |
|Participating Actors | User| 
|Goal | To show the selected users information|
|Trigger|When user name is touched|
|Precondition|Their is a username that is visible on screen|
|Postcondition|Show contact information for selected username|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/UserProfileViewActivityTest.java)|
|Issues||

##Searching
| Use case U04.01.01 | |
| ----- | ----- |
|Use case name | Keyword game search |
|Participating Actors | Borrower| 
|Goal | Show list of games not borrowed matching list of keywords|
|Trigger|Search button is touched|
|Precondition|On search screen|
|Postcondition|List of games is presented|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints|The games returned are not borrowed|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

| Use case U04.02.01 | |
| ----- | ----- |
|Use case name | Search result format |
|Participating Actors | Borrower| 
|Goal | To show the description, owner name and status of the games in list|
|Trigger|The search results were returned|
|Precondition|A search was conducted|
|Postcondition|All relevant information is displayed|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints|Games are not borrowed|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U04.03.01 | |
| ----- | ----- |
|Use case name | Add game to Watchlist |
|Participating Actors | Borrower| 
|Goal | Add game to watchlist|
|Trigger|Push add to watchlist button|
|Precondition|Logged in, On detailed game information page|
|Postcondition|Game is on watchlist|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

| Use case U04.04.01 | |
| ----- | ----- |
|Use case name | Game availability notification |
|Participating Actors | Borrower| 
|Goal | Notify borrower that game is available|
|Trigger|Game becomes available |
|Precondition|Game becomes available|
|Postcondition|User was notified based on preference|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Bidding
| Use case U05.01.01 | |
| ----- | ----- |
|Use case name | Bid for game with money |
|Participating Actors | Borrower| 
|Goal | Bid has been placed|
|Trigger|User touches submit button|
|Precondition|Logged in, Bid was entered|
|Postcondition|Bid was placed|
|Basic Flow||
|Exceptions|Invalid bid|
|Qualities||
|Constraints|Range of available bids|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U05.02.01 | |
| ----- | ----- |
|Use case name | View Bids |
|Participating Actors | Borrower| 
|Goal | View list of games bidded on that are pending|
|Trigger||
|Precondition|Logged in, User is in the borrowed games screen|
|Postcondition|Borrower can see list of bids, each with user name, description and their bid|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U05.03.01 | |
| ----- | ----- |
|Use case name | Notified of Bid |
|Participating Actors | Owner| 
|Goal | Notify Owner of bid|
|Trigger|Bid is placed|
|Precondition|Game exists to be bid on|
|Postcondition|Owner is notified by their preferred method|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U05.04.01 | |
| ----- | ----- |
|Use case name | View a list of my games with bids |
|Participating Actors | Owner| 
|Goal | View list of games with bids|
|Trigger|In my games library|
|Precondition|Logged in, There are games in my library|
|Postcondition|Able to view bids on games|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U05.05.01 | |
| ----- | ----- |
|Use case name | View bid history |
|Participating Actors | Owner| 
|Goal | To view the bid history of a single game|
|Trigger||
|Precondition|Logged in, Owner is in detailed game information|
|Postcondition|Can view bid history|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U05.06.01 | |
| ----- | ----- |
|Use case name | Accepting Bid |
|Participating Actors | Owner| 
|Goal | Accept certain bid and decline all others|
|Trigger|Accept bid button|
|Precondition|Logged in, Game has bid|
|Postcondition|The bid is accepted and the others are declined, item status is changed to borrowed|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U05.07.01 | |
| ----- | ----- |
|Use case name | Decline Bid |
|Participating Actors | Owner| 
|Goal | Decline a bid|
|Trigger|Decline bid button|
|Precondition|Logged in, There is a bid on a game|
|Postcondition|The bid is declined and no longer shown|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Borrowing
| Use case U06.01.01 | |
| ----- | ----- |
|Use case name | View a list of games borrowed |
|Participating Actors | Borrower| 
|Goal | View a list of games borrowed|
|Trigger|touch borrowed games from hamburger menu|
|Precondition|Logged in|
|Postcondition|Able to view games in borrowed games list|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

| Use case U06.02.01 | |
| ----- | ----- |
|Use case name | View a list of games being borrowed |
|Participating Actors | Owner| 
|Goal | View list of games being borrowed|
|Trigger|Hamburger menu touch My games|
|Precondition|Logged in|
|Postcondition||
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made, will be shown categorically in my games list through filter. [Test Location](https://github.com/CMPUT301W16T18/GameXchange/blob/master/src/GameXchange/app/src/androidTest/java/ca/ualberta/cmput301w16t18/gamexchange/SearchListActivityTest.java)|
|Issues||

##Returning
| Use case U07.01.01 | |
| ----- | ----- |
|Use case name | Set Return status |
|Participating Actors | Owner| 
|Goal | Change game status to available|
|Trigger|Game returned button|
|Precondition|Logged in, game is borrowed|
|Postcondition|Game is available|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Offline Behaviour
| Use case U08.01.01 | |
| ----- | ----- |
|Use case name | Offline Declaration of Game |
|Participating Actors | Owner| 
|Goal | To push game to database|
|Trigger|Network connectivity|
|Precondition|Logged in, not connected to network|
|Postcondition|The game is pushed to the database|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints|User data is lost before network connectivity is established|
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Photographs
| Use case U09.01.01 |  |
| ----- | ----- |
|Use case name | Attach Photograph to Game |
|Participating Actors | Owner | 
|Goal | Add a picture to the game object |
|Trigger| Owner editing or creating a game |
|Precondition| Owner is in game edit screen |
|Postcondition| Picture is added to database and shown with item |
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints| picture is less than 65536 bytes |
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U09.02.01 | |
| ----- | ----- |
|Use case name | Remove an attached photo |
|Participating Actors | Owner | 
|Goal | Remove an image from a game description |
|Trigger| Owner |
|Precondition| In edit game screen |
|Postcondition| Image is no longer in the database associated with the game |
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints| |
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U09.03.01 | |
| ----- | ----- |
|Use case name | View an attached photo |
|Participating Actors | Owner, Borrower | 
|Goal | View photo attached to an game |
|Trigger| |
|Precondition| User enters game detail screen |
|Postcondition|Photo is shown on screen |
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints| |
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U09.04.01 | |
| ----- | ----- |
|Use case name | Max Photo Size |
|Participating Actors | System Admin | 
|Goal | Limit photo size |
|Trigger| Photo is being uploaded |
|Precondition| Photo is attached |
|Postcondition| Photo is uploaded or rejected |
|Basic Flow||
|Exceptions|Photo is too large|
|Qualities||
|Constraints| |
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

##Location
| Use case U10.01.01 | |
| ----- | ----- |
|Use case name | Specify Trading Location |
|Participating Actors | Owner | 
|Goal | Specify a geo location on a map to trade |
|Trigger|Owner touch specify trade location button|
|Precondition|The game biding is accepted by the owner|
|Postcondition|Trading location will be addressed|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||

| Use case U10.01.02 | |
| ----- | ----- |
|Use case name | Get Trading Location |
|Participating Actors | Borrower | 
|Goal | Show the trading location where the owner specified to the borrower |
|Trigger|Borrower touch show trading location|
|Precondition|The owner has specified the trading location|
|Postcondition|The borrower can see the trading location|
|Basic Flow||
|Exceptions||
|Qualities||
|Constraints||
|Includes||
|Extends||
|Related Artifacts||
|Notes|Will be further documented as design decisions are made|
|Issues||