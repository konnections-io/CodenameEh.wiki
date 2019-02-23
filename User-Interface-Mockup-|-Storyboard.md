Outlined below are a few UI mockups from our application.

**Example Sequences**

User opens app -> Login to profile -> Select book from booklist -> Accept borrow request

User opens app -> Login to profile -> Click add button -> Enter/Scan ISBN -> Adds book to owned list

User opens app -> Login to profile -> Searches for book by title -> Clicks on book from other user -> Request book

User opens app -> Login to profile -> Opens search menu -> Clicks suggestion -> Views suggested book details

**Login** - user can login with existing profile or create a new one, pressing the login button to go to the Booklist UI, or create profile button to go the registration UI.

![](https://i.imgur.com/Ug8j0IO.png)

**Booklist** - displays a list of the user's current books (owned/borrowed), add books to your collection with add button. Comes from the Login UI. Can press the search icon to go to the search UI, the menu button to go to the Main Menu UI. The "All" tab contains book information of all books owned and borrowed in a list, "owned" tab for all currently owned books, "borrowed" tab for access to the borrowed UI. The lists contain the book title, optional photo, and description of each book listed.

![](https://i.imgur.com/4vmZJ0m.png)

**Book Description** - displays details of a selected Book (photograph if assigned, book author, book title, ISBN, other optional information), as well as who currently has this book in their possession. Comes from Borrowing UI and Booklist UI. Depending on how the user is viewing this UI, different buttons are accessible; if the user is in possession of the book and owns the book, they may press the edit button to edit the details of their book. If the user is viewing another user's book, they may press the Request book button to send a request to that user's notifications. Only the owner can see the text "Requested by following users:" which is followed by a list of all users currently requesting the book.

![](https://imgur.com/hDQzmLw.png)

**User Profile** - displays user profile details, able to edit details from Main Menu UI. Comes from the Main Menu UI.

![](https://i.imgur.com/lZRXkFR.png)

**Search books** - Search for books, also offers suggestions based on owned books/previous borrows. Comes from the Book list UI. Can search keywords in the search bar or select suggestions for a list of books to be viewed. Each book contains its description, and the user in possession of the book. Only contains books not currently accepted or borrowed. Each book displayed leads user to Book Description UI.

![](https://i.imgur.com/6jiIZTN.png)

**Menu** - Side bar. View notifications UI (requests, accepting, etc.), view profile UI, search profiles UI, go to edit profile UI, move to the scan UI, and logout, pressing the correspondingly labeled button. Comes from the book list UI via a button press. Notifications may have a number beside the name describing how many notifications have appeared since last checking the notifications UI. Logout takes user to Login UI.

![](https://imgur.com/xz6jAIV.png)

**Scan** - UI for scanning book ISBN, can be used to request, borrow, add, etc. Comes from either Main Menu UI or Managing UI.

![](https://i.imgur.com/bob8Zzj.png)

**Notifications** - UI for viewing notifications, including if someone accepted user's request or if someone requests user's book. Comes from the Main Menu UI. Can accept or decline request, with accepting taking user to specify geo-location UI

![](https://imgur.com/T36dcJM.png)

**Geo-location specifier** - UI for specifying geo-location with additional details to pickup book for the requester. Comes from notifications UI. Send button sends the information to the other user's notifications that user must fill in, except the optional information.

![](https://imgur.com/afw1dXv.png)

**Borrowing** - UI for viewing all books related to user's borrowing, displaying 3 distinct lists of books. Comes from book list UI. One list displays all requested but not received books, another displays all currently held books borrowed, and the bottom contains the history of all books borrowed. Each book can be accessed by the user to go to its detailed UI page description. Each occurrence in each list displays book description and owner's username.

![](https://imgur.com/UBDLSYP.png)

**Managing** - UI for editing or adding a new book currently owned and in possession of the user. Comes from book list UI. There is a scan button to take the user to the Scan UI to fill in the book description, Title, Author, ISBN text field inputs for the user to input (may already be filled in if filled in before), and a photograph placement, with the option to edit and potentially delete said photograph. There is a button to delete the entire book from the user's library, and a save button to save the newly edited book to the user's possession. Cannot edit if currently held by another user.

![](https://imgur.com/AoHWR62.png)

**Search profiles** - UI for searching and viewing other users' profiles. Comes from the Main Menu UI. There is a search bar to input a user's name, search button to begin searching for a user fitting that name, else it displays nothing. If it finds a user, the information (contact information) is displayed.

![](https://imgur.com/dWpePmv.png)

**User profile edit** - UI for editing already filled in contact information, and an empty text box for a new password. Comes from the main menu UI. Username cannot change and is displayed at the top of the screen. User can edit the 3 text boxes and press the save button to apply the changes. 

![](https://imgur.com/ZDjIhuz.png)

**Registration** - UI for creating a profile, comes from the Login UI. User must input their name, phone number, email, unique username (must be unique, else cannot create), a password, and genres/keywords to help with suggestions to borrow books (option, separated by commas). Anything not optional must be filled in and valid in order to successfully press the create account button to take the user to the book list UI.

![](https://imgur.com/2DPY7is.png)