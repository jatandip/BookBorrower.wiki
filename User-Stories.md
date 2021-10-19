## Table of Contents

### Books

[US 01.01.01](#us01.01.01)

[US 01.02.01](#us01.02.01)

[US 01.03.01](#us01.03.01)

[US 01.04.01](#us01.04.01)

[US 01.05.01](#us01.05.01)

[US 01.06.01](#us01.06.01)

[US 01.07.01](#us01.07.01)

### User profile

[US 02.01.01](#us02.01.01)

[US 02.02.01](#us02.02.01)

[US 02.03.01](#us02.03.01)

### Searching

[US 03.01.01](#us03.01.01)

[US 03.02.01](#us03.02.01)

### Requesting

[US 04.01.01](#us04.01.01)

[US 04.02.01](#us04.02.01)

[US 04.03.01](#us04.03.01)

[US 04.04.01](#us04.04.01)

### Accepting

[US 05.01.01](#us05.01.01)

[US 05.02.01](#us05.02.01)

[US 05.03.01](#us05.03.01)

[US 05.04.01](#us05.04.01)

### Borrowing

[US 06.01.01](#us06.01.01)

[US 06.02.01](#us06.02.01)

[US 06.03.01](#us06.03.01)

### Returning

[US 07.01.01](#us07.01.01)

[US 07.02.01](#us07.02.01)

### Photographs

[US 08.01.01](#us08.01.01)

[US 08.02.01](#us08.02.01)

[US 08.03.01](#us08.03.01)

### Location

[US 09.01.01](#us09.01.01)

[US 09.02.01](#us09.02.01)


## User Stories


### Books

Identification | Description
--------------- | ----------------
<a name="us01.01.01"> US 01.01.01 | As an owner, I want to add a book in my books, each denoted with a clear, suitable description (at least title, author, and ISBN).
<a name="us01.02.01"> US 01.02.01 | As an owner, I want the book description by scanning it off the book (at least the ISBN).
<a name="us01.03.01"> US 01.03.01 | As an owner or borrower, I want a book to have a status to be one of: available, requested, accepted, or borrowed.
<a name="us01.04.01"> US 01.04.01 | As an owner, I want to view a list of all my books, and their descriptions, statuses, and current borrowers.
<a name="us01.05.01"> US 01.05.01 | As an owner, I want to view a list of all my books, filtered by status.
<a name="us01.06.01"> US 01.06.01 | As an owner, I want to view and edit a book description in my books.
<a name="us01.07.01"> US 01.07.01 | As an owner, I want to delete a book in my books.


### User Profile

Identification | Description
--------------- | ----------------
<a name="us02.01.01"> US 02.01.01 | As an owner or borrower, I want a profile with a unique username and my contact information.
<a name="us02.02.01"> US 02.02.01 | As an owner or borrower, I want to edit the contact information in my profile.
<a name="us02.03.01"> US 02.03.01 | As an owner or borrower, I want to retrieve and show the profile of a presented username.


### Searching

Identification | Description
--------------- | ----------------
<a name="us03.01.01"> US 03.01.01 | As a borrower, I want to specify a keyword, and search for all books that are not currently accepted or borrowed whose description contains the keyword.
<a name="us03.02.01"> US 03.02.01 | As a borrower, I want search results to show each book with its description, owner username, and status.


### Requesting

Identification | Description
--------------- | ----------------
<a name="us04.01.01"> US 04.01.01 | As a borrower, I want to request a book that is not currently accepted or borrowed.
<a name="us04.02.01"> US 04.02.01 | As a borrower, I want to view a list of books I have requested, each book with its description, owner username, and status.
<a name="us04.03.01"> US 04.03.01 | As an owner, I want to be notified of a request.
<a name="us04.04.01"> US 04.04.01 | As an owner, I want to view all the requests on one of my books.


### Accepting

Identification | Description
--------------- | ----------------
<a name="us05.01.01"> US 05.01.01 | As an owner, I want to accept a request on one of my books. (Any other requests on the book are declined.)
<a name="us05.02.01"> US 05.02.01 | As an owner, I want to decline a request on one of my books.
<a name="us05.03.01"> US 05.03.01 | As a borrower, I want to be notified of an accepted request.
<a name="us05.04.01"> US 05.04.01 | As a borrower, I want to view a list of books I have requested that are accepted, each book with its description, and owner username.


### Borrowing

Identification | Description
--------------- | ----------------
<a name="us06.01.01"> US 06.01.01 | As an owner, I want to hand over a book by scanning the book ISBN code and denoting the book as borrowed.
<a name="us06.02.01"> US 06.02.01 | As a borrower, I want to receive an accepted book by scanning the book ISBN code to confirm I have borrowed it.
<a name="us06.03.01"> US 06.03.01 | As a borrower, I want to view a list of books I am borrowing, each book with its description and owner username. 


### Returning

Identification | Description
--------------- | ----------------
<a name="us07.01.01"> US 07.01.01 | As a borrower, I want to hand over a book I borrowed by scanning the book ISBN code to denote the book as available.
<a name="us07.02.01"> US 07.02.01 | As an owner, I want to receive a returned book by scanning the book ISBN code to confirm I have it available.


### Photographs

Identification | Description
--------------- | ----------------
<a name="us08.01.01"> US 08.01.01 | As an owner, I want to optionally attach a photograph to a book of mine.
<a name="us08.02.01"> US 08.02.01 | As an owner, I want to delete any attached photograph for a book of mine.
<a name="us08.03.01"> US 08.03.01 | As an owner or borrower, I want to view any attached photograph for a book.


### Location

Identification | Description
--------------- | ----------------
<a name="us09.01.01"> US 09.01.01 | As an owner, I want to specify a geo location on a map of where to receive a book when I accept a request on the book.
<a name="us09.02.01"> US 09.02.01 | As a borrower, I want to view the geo location of where to receive a book I will be borrowing.