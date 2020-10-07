**************** = needs more thought  
*username is passed into every activity after login success

## Books

**US 01.01.01** - **_As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN)._**

Rationale: Users have a button in MyBooksActivity that sends intent to and opens CreateBookActivity with their username attached. This allows them to create a Book object under their username in the database. CreateBookActivity requires input of at least title, author and ISBN to complete.

**US 01.02.01** - **_As an owner, I want the book description by scanning it off the book (at least the ISBN)._**

Rationale: *********** prof said i want the description to pop up after scanning the ISBN-- so check database objects with corresponding ISBN

**US 01.03.01** - **_As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed._**

Rationale: Book objects have an additional attribute of 'Status' in the database, possible fields for Status are:    

&emsp;&emsp;'available' = Initial Status upon Owner completion of CreateBookActivity. Also becomes the Status after completion of ReturningScanActivity. Book is visible to Borrowers.
    
&emsp;&emsp;'requested' = Borrower can set the Status of an available Book to 'requested'. Owner will be able to see Borrower's request and username. Book is still visible to other Borrowers. *************
    
&emsp;&emsp;'accepted' =  Owner has accepted Borrower's request. Book is no longer visible to other Borrowers.
    
&emsp;&emsp;'borrowed' = Borrower is in possession of Owner's Book. Status is set after Owner and Borrow complete LendingScanActivity.

****************** statuses have colours

**US 01.04.01** - **_As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers._**

Rationale: Users in MyBooksActivity can see a list of all the Books they own. Each Book in the list also displays Status, and if applicable, the current Borrower.  
*************** auto sort books?

**US 01.05.01** - **_As an owner, I want to view a list of all my books, filtered by status._**

Rationale: Each User in MyBooksActivity is able to select a filter option to view only Books with a specific Status.

**US 01.06.01** - **_As an owner, I want to view and edit a book description in my books._**

Rationale: Users are able to select Books in the MyBooksActivity list which sends intent to EditBookActivity with the Book passed.

**US 01.07.01** - **_As an owner, I want to delete a book in my books._**

Rationale: Users are able to delete a Book from the database in EditBookActivity  
************ or MyBooksActivity longpress to delete+YESNOdialog/recyclerview slide to delete

## User profile

**US 02.01.01** - **_As an owner or borrower, I want a profile with a unique username and my contact information._**

Rationale: Users have access to CreateAccountActivity which is opened from LoginActivity. CreateAccountActivity requires input of desired username, email, phone number, and two matching passwords to complete. Database is searched for input username and the activity notifies the User if username already taken. Otherwise the account is created in the database.

**US 02.02.01** - **_As an owner or borrower, I want to edit the contact information in my profile._**

Rationale: Users are able to open EditProfileActivity from MyBooksActivity. MyBooksActivity contains their username and this is passed to EditProfileActivity in order to pull their information from the database. In EditProfileActivity, Users can edit any of their information except username. Prompt for confirmation when user clicks 'Save Changes' and edit database upon confirmation.

**US 02.03.01** - **_As an owner or borrower, I want to retrieve and show the profile of a presented username._**

Rationale: Borrowers are able to view an Owner's profile by clicking the visible username when requesting a Book. Similarly, Owners are able to view a Borrower's profile by clicking the visible username when accepting a request.

## Searching

**US 03.01.01** - **_As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword._**

Rationale: From MyBooksActivity, Users can start SearchBooksActivity where they can input a string to search the database. The search only returns matching Book objects that they don't own, with the Status 'available' or 'requested'. Results are displayed to the User in a list similar to MyBooksActivity.

**US 03.02.01** - **_As a borrower, I want search results to show each book with its description, owner username, and status._**

Rationale: After searching, the results displayed in SearchBooksActivity are clickable and display the Book's details and photo if applicable. The Owner's username is also displayed and is clickable. The status is displayed as a coloured icon or text.

### Requesting

**US 04.01.01**  
As a borrower, I want to request a book that is not currently accepted or borrowed.

**US 04.02.01**  
As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status.

**US 04.03.01**  
As an owner, I want to be notified of a request.

**US 04.04.01**  
As an owner, I want to view all the requests on one of my books.

### Accepting

**US 05.01.01**  
As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)

**US 05.02.01**  
As an owner, I want to decline a request on one of my books.

**US 05.03.01**  
As a borrower, I want to be notified of an accepted request.

**US 05.04.01**  
As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.

### Borrowing

**US 06.01.01**  
As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.

**US 06.02.01**  
As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.

**US 06.03.01**  
As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. 

### Returning

**US 07.01.01**  
As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.

**US 07.02.01**  
As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.

### Photographs

**US 08.01.01**  
As an owner, I want to optionally attach a photograph to a book of mine.

**US 08.02.01**  
As an owner, I want to delete any attached photograph for a book of mine.

**US 08.03.01**  
As an owner or borrower, I want to view any attached photograph for a book.

### Location

**US 09.01.01**  
As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.

**US 09.02.01**  
As a borrower, I want to view the geo location of where to receive a book I will be borrowing.