## Live Version Here:
https://cmput301.atlassian.net/secure/RapidBoard.jspa?rapidView=1&projectKey=CMPUT

## Books

~**US 01.01.01** - **_As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN)._**~

Rationale: So that owners can add a new book to their collection by providing the required information and scanning the ISBN with the camera.\
Risk: Low\
Story Points: 3

~**US 01.02.01** - **_As an owner, I want the book description by scanning it off the book (at least the ISBN)._**~

Rationale: So that owners can scan a book with the camera to pick up the ISBN and avoid any mistake. Also automates the user's ability to select a book.\
Risk: High\
Story Points: 5

~**US 01.03.01** - **_As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed._**~

Rationale: So that owners can track the status of their books.\
Risk: Low\
Story Points: 1

~**US 01.04.01** - **_As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers._**~

Rationale: So that owners can have a list view with information regarding their books and update the description if necessary.\
Risk: Low\
Story Points: 2

~**US 01.05.01** - **_As an owner, I want to view a list of all my books, filtered by status._**~

Rationale: So that owners can find a list of books matching a specified status.\
Risk: Medium\
Story Points: 3

~**US 01.06.01** - **_As an owner, I want to view and edit a book description in my books._**~

Rationale: So that owners can make corrective changes to their books.\
Risk: Low\
Story Points: 3

~**US 01.07.01** - **_As an owner, I want to delete a book in my books._**~

Rationale: So that owners can make a book unavailable for new borrow requests.\
Risk: Low\
Story Points: 1


## User profile

~**US 02.01.01** - **_As an owner or borrower, I want a profile with a unique username and my contact information._**~

Rationale: So that users can have personal accounts with their information to keep track of their actions.\
Risk: Medium\
Story Points: 2
 
~**US 02.02.01** - **_As an owner or borrower, I want to edit the contact information in my profile._**~

Rationale: So that owners can make changes to update their contact information.\
Risk: Low\
Story Points: 1

~**US 02.03.01** - **_As an owner or borrower, I want to retrieve and show the profile of a presented username._**~

Rationale: So that users can click on a presented username to view the contact information of the user.\
Risk: Medium\
Story Points: 2

## Searching

~**US 03.01.01** - **_As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword._**~

Rationale: So that borrowers can search for books available using a keyword and refine search results.\
Risk: High\
Story Points: 3

~**US 03.02.01** - **_As a borrower, I want search results to show each book with its description, owner username, and status._**~

Rationale: So that borrowers have a list view with information about the books available and choose to send a borrow request based on the status.\
Risk: Medium\
Story Points: 2

## Requesting

~**US 04.01.01** - **_As a borrower, I want to request a book that is not currently accepted or borrowed._**~

Rationale: So that borrowers can send a borrow request to the owner of a book and avoid requesting an unavailable book.\
Risk: Low\
Story Points: 2

~**US 04.02.01** - **_As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status._**~

Rationale: So that borrowers can keep track of their request, find information about the owners, and see if any request was declined.\
Risk: Low\
Story Points: 2

~**US 04.03.01** - **_As an owner, I want to be notified of a request._**~

Rationale: So that owners are aware of new requests on their books.\
Risk: Low\
Story Points: 1

~**US 04.04.01** - **_As an owner, I want to view all the requests on one of my books._**~

Rationale: So that owners have a list view of the requests that have been made on a particular book and decide to accept one.\
Risk: Low\
Story Points: 2

## Accepting

~**US 05.01.01** - **_As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)_**~

Rationale: So that we can “complete” the process of lending a book. Should notify all users who have requested including those who were declined.\
Risk: Medium\
Story Points: 2

~**US 05.02.01** - **_As an owner, I want to decline a request on one of my books._**~

Rationale: So that the person who requested knows that they won’t be able to borrow the book\
Risk: Medium\
Story Points: 2

~**US 05.03.01** - **_As a borrower, I want to be notified of an accepted request._**~

Rationale: So that borrowers know if they have successfully borrowed a book\
Risk: Low\
Story Points: 1

~**US 05.04.01** - **_As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username._**~

Rationale: So that borrowers can see all their borrowed books\
Risk: Medium\
Story Points: 2

## Borrowing

~**US 06.01.01** - **_As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed._**~

Rationale: So that owners can scan the ISBN to ensure the correct book is handed over.\
Risk: High\
Story Points: 2

~**US 06.02.01** - **_As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it._**~

Rationale: So that borrowers can scan the ISBN to ensure the right book is borrowed when receiving a book.\
Risk: High\
Story Points: 2

~**US 06.03.01** - **_As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username._**~

Rationale: So that the borrower can see all of their borrowed books, find information about the owners and remember to return the books.\
Risk: Medium\
Story Points: 2

## Returning

~**US 07.01.01** - **_As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available._**~

Rationale: So that borrowers can ensure the right book is being returned by scanning the ISBN.\
Risk: High\
Story Points: 2

~**US 07.02.01** - **_As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available._**~

Rationale: So that owners can ensure the right book is being received by scanning the ISBN.\
Risk: High\
Story Points: 2

## Photographs

~**US 08.01.01** - **_As an owner, I want to optionally attach a photograph to a book of mine._**~

Rationale: So that owners and borrowers can see what a book looks like and help owners share more details about a book.\
Risk: Low\
Story Points: 2

~**US 08.02.01** - **_As an owner, I want to delete any attached photograph for a book of mine._**~

Rationale: So that owners can remove an incorrect or outdated picture.\
Risk: Low\
Story Points: 2

~**US 08.03.01** - **_As an owner or borrower, I want to view any attached photograph for a book._**~

Rationale: So that owners and borrowers know what the book looks like and borrowers can make decisions based on the condition of the book as depicted in the picture.\
Risk: Low\
Story Points: 1

## Location

~**US 09.01.01** - **_As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book._**~

Rationale: So that an owner can coordinate where they will drop off a book.\
Risk: Medium\
Story Points: 3

~**US 09.02.01** - **_As a borrower, I want to view the geo location of where to receive a book I will be borrowing._**~

Rationale: So that borrowers know where to pick up a book.\
Risk: High\
Story Points: 3