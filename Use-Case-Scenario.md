

### _**Scenario 1**_
Title: Add member. <br>
Actor: Librarian. <br>
Description: <br>
Only Librarian can add new member in the Library Management System. New member will contain member registration number, password, re-write password, name, email, major, valid date of a membership given input in the system by librarian for the first time. <br>

Exception:  <br>
* Server busy.
* No internet Connection. <br>
Pre-condition: <br>
* Already a member? Sign in.
* Give a strong password (8 digits with at least a character). <br>
Post-Condition:<br>
* Member Added Successfully.
* Write re-password correctly.
* Member add decline.

### _**Scenario 2**_

Title: Remove Member. <br>
Actor: Librarian <br>
Description: <br>
Librarian can remove member from the system to remove from accessing the system. Besides, member will also be removed automatically after the validity of membership is over.  <br>

Exception: <br>
* Server busy
* No internet connection <br>
Pre-condition: <br>
* Librarian has to input a valid member id.<br>

Post-condition: <br>
* Member id not found. Please input valid id.
* Member removed successfully.

### _**Scenario 3**_

Title: Search Member. <br>
Actor: Librarian <br>
Description:  <br>
Search member will possible from librarian side. Librarian can see all members and search a specific member. Librarian can search in multiple ways.  An option named “Search by” will appear with multiple option containing member id, name, email, Course major.  Librarian can choose any option and will get a input keyword option to search the way he/she choose. <br>

Exception:<br>
* Server Busy.
* No internet Connection. <br>
Pre-condition:<br>
* Librarians have to input correct information of member.
* Librarian will choose only one option specially member id that is unique. <br>
Post-condition: <br>
* Member information cannot be found. Check if he/she is member of this library.
* Member found and showing the information of the member.



### _**Scenario 04**_

Title: Return book. <br>
Actor: Member. <br>
Description:<br>
Only member can return book through the Library Management System physically. The member should contain the book, book id and member id to return the book successfully. <br>

Exception: 
* Network error.
* Server busy/loaded.
* Database error.<br>
Pre-condition:<br>
* Return the book physically.
* Log in to update the info.
* Give correct password.<br>
                                 
Post-condition:<br>
* Member id error.
* Password wrong. Give correct password.
* Logged in successfully.
* Book name error.
* Book id error.
* Book returned successfully.

### _**Scenario 05**_

Title: Booklist. <br>
Actor: Librarian and Member. <br>
Description: <br>
Booklist is important to check a specific book’s availability. So that the
book can be borrowed or not. Booklist function will show all the books with information in a list and it will contain book subject, title, author name, copyright of the book, edition number, total pages, ISPBN code number, number of copies and the name of library. <br>
Exception: <br>
* Network error.
* Server busy/loaded.
* Database error.<br>

Pre-condition: <br>
* Already a member? Sign in
* Give a strong password (8 digits with character).
* If already a member, log in
* Give correct password.<br>
Post-condition:<br>
Member added successfully.
* Give authentic password again.
* Member added.
* If already a member, give correct password.
* Logged in successfully.


### _**Scenario 06**_

Title: Print booklist.<br>
Actor: Librarian and Member.<br>
Description: <br>
Print booklist is an option to see the books members got and can keep evidence/records in pdf copy. It will give an option to print the list of books that library has or hasn’t. It can be saved in pdf file. This function also chooses the page style, page limits etc.<br>
Exception:<br>
Network error.
Server busy/loaded.
Database error.<br>
Pre-condition: <br>
* Already a member? Sign in
* Give a strong password (8 digits with character).
* If already a member, log in
* Give correct password.<br>
Post-condition:<br>
* Member added successfully.
* Give authentic password again.
* Member added.
* If already a member, give correct password.
* Logged in successfully.

### _**Scenario 07**_
Title: About.<br>
Actor: Librarian and Member.<br>
Description: <br>
About is an option where the all information about this Library Management System and collaborators’ data will be stored. <br>
Exception:<br>
* Network error.
* Server busy/loaded.
* Database error.<br>

### _**Scenario – 08**_

Title : Search book	<br>	
Actor : Librarian<br>
Description:	<br>
Only librarian can search in multiple ways.An option named “Search by” will appear with multiple option containing member id, name, email, Course major.User can choose any option and will get a input keyword option to search the way he/she choose.<br>
Exception: <br>
* Internet Connection Error<br>
Pre condition: <br>
* Recommendation only Book Id.<br>
Post condition:<br>
* Book not found because of not added that book in library.
* Search Book successfully.

Scenario – 09

Title : Add book. <br>
Actor : Librarian <br>
Description: <br>
Only Librarian can add new book in the library. New book will contain book subject, tittle, author name, copyright of the book, edition number, total pages, ISBN code number, number of copies, the name of library. <br>
Exception: <br>
* Internet Connection Error <br>
Pre condition:<br>
* Add book will require book id.
* Add book also can be completed with book name, autor name and major.<br>
Post condition:<br>
* Book added Successfully.
* Book added decline because of don’t give any required.





### _**Scenario – 10**_

Title: Borrow book <br>
Actor: Librarian <br>
Description: <br>
Only member can borrow book by book id and member id also member can see the current date and choose the return date from library management system.<br>
Exception: <br>
* Internet Connection Error<br>
Pre condition:<br>
* Borrow option need a validity check of membership.
* To borrow book book id and member id is required. <br>
Post condition: <br>
* Book not available.
* Book found. One more step to borrow.

### _**Scenario – 11**_

Title : Remove book<br>
Actor : Librarian<br>
Description:<br>
Only librarian can remove book just by entering the book id from library management system.<br>

Exception:<br>
* Internet Connection Error<br>
Pre condition:<br>
* To remove book librarian will need to input book id.<br>
Post condition:<br>
* Successfully removed book.
* Book cannot be removed right now.





















