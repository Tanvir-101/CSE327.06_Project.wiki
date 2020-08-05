# **_SRS Chapter 1_**

## **_Introduction_**
With the increase in the number of readers, better management of libraries system is required. The Library management system focuses on improving the management of libraries in a city or town. “What If you can check whether a book is available in the library through your phone?” or “what if instead of having different library cards for different libraries you can just have one?” or “you can reserve a book or issue a book from your phone sitting at your home!”. The Integrated Library Management system provides you the ease of issuing, renewing or reserving a book from a library within your town through your phone. The Integrated Library Management system is developed on the android platform which basically focuses on issuing, renewing, and reserving a book.

1.1 **Purpose** <br>
The purpose of the project is to maintain the details of books and library members of different libraries. The main purpose of this project is to maintain an easy circulation system between clients and the libraries, to issue books using single library member id number, also to search and borrow any book from different available libraries and to maintain details about the user (fine, address, phone number). Moreover, the user can check all these features from their home.

1.2 **Intended Audience** <br>
The intended audiences for this document are:<br>
* The team members of Innovative library Solutions. This document will be reviewed frequently by the above audiences to check if the different phases of the project are being completed by meeting the given requirements. If there are any changes in the requirements in the course of the project they must be included in this document by making the necessary changes.

1.3 **Intended Use** <br>
The intended audience consists of<br>
* Software Project Managers
* Software Engineers
* Software Developers
* Library Organizer


1.4 **Product Scope** <br>
Project Title: Library Management System 
Prepared By: Students of North South University, Dhaka, Bangladesh.
Project Justification:
This project is basically updating the manual library system into an internet based application so that the users can know the details of their account, availability of books, etc.
Product Characteristics and Requirements :
1. Secured database.
2. User tracking
3. Search feature
4. Calculating fines
5. Checking the availability of books.
6. Students will get an E-mail before the due date in order to avoid fines.
Project Management Deliverables:
Project plan, Research finding report, Work breakdown structure,
The scope statement, Project charter, Training manuals, lessons learned report, etc.
Product-related deliverables:
Research reports, design documents, software code, hardware, test plan, project benefit measurement plan, etc.

Project Success Criteria: Our main goal is to complete this project within the allotted deadline and also within the budget allotted. It is necessary to develop a method for capturing the benefits while the library management system is being developed, tested, and after it is rolled out. If the project takes a little longer to complete or costs a little more than planned, the firm will still view it as a success if it has a good payback and helps promote the firm’s image as an excellent management organization


1.5 **Risk Definition** <br>
There is no market risk because this is a university library management system. But there can be a risk of finding all kinds of books such as a university student needs different kinds of books, so, a lot of books should be stored in the database and for that database should be in huge size. A huge database can slow down processing. This point should be in mind while developing the system.

 <br> <br> <br>

# **_SRS Chapter 2_**
## **_Overall Description_**
Product Perspective: <br>
The implementation of Library Management starts with entering and updating master records like book details, library information. Any further transaction like book issue, book return will automatically update the current books. The proposed Library Management System will take care of the current book detail at any point in time. The book issue, book return will update the current book details automatically so that the user will get the updated current book details. <br>
Product function: The main purpose of this project is to reduce the manual work. This software is capable of managing Book Issues, Returns, and Calculating/Managing Fine. Generating various Reports for Record-Keeping according to end-user requirements. <br>
This System will provide search functionality to facilitate the search for resources. This search will be based on various categories viz. book name or the ISBN. Also, an Advanced Search feature is provided in order to search for various categories simultaneously.

2.1 **User Classes and Characteristics:** <br>
* User module: In the user module, the user will check the availability of the books.  <br>
* Book return  <br>
* administration module: The following are the submodule in the administration module.  <br>
* Register user  <br>
* entry book details <br>
* Book issue  
There are various kinds of users for the product. Usually, web products are visited by various users for different reasons. <br>
* students who will be using the above features by accessing the Library online.
* A librarian who will be acting as the controller and he will have all the privileges of an administrator.

2.2 **User Needs:** <br>
The software provides a good graphical interface for the user any administrator can operate on the system, performing the required task such as create, update, viewing the details of the book.<br>
* Allows users to view quick reports like Book Issues/Returned etc in between a particular time.
* Stock verification and search facility based on different criteria.

The user of this product needs not be a computer expert. Even an active user can also operate the system. The user interfaces are to be made so simple that anybody can be comfortable in working with the system in just a few minutes. The basic things which are required in a user are:<br>
* Users should know what the computer is.
* User should understand English
* User must know which key (button or keyboard) does what
* User must have experience in library management.

PROBLEM STATEMENT:<br>
The problem occurred before having computerized system includes:<br>

**File lost**<br>
When a computerized system is not implemented file is always lost because of the human environment. Some times due to some human error there may be a loss of records.<br>

**File damaged** <br>
When a computerized system is not their file is always lost due to some accident like spilling of water by some member on file accidentally. Besides some natural disasters like floods or fires may also damage the files.<br>

**Difficult to search record** <br>
When there is no computerized system there is always a difficulty in searching of records if the records are large in number.<br>

**Space consuming** <br>
After the number of records becomes large the space for physical storage of file and records also increases if no computerized system is implemented.<br>

**Cost consuming** <br>
As there is no computerized system to add each recording paper will be needed which will increase the cost for the management of the library.<br>

2.3 **Operating Environment:** <br>
The product will be operating in the windows environment. Also, it will be compatible with the IE 6.0. Most of the features will be compatible with the Mozilla firefox & Opera 7.0 or higher version. The only requirement to use this online product would be an internet connection.<br>

Books and student maintenance modules are also included in this system which would keep track of the students using the library and also a detailed description of the books a library contains. With this computerized system, there will be no loss of book record or member record which generally happens when a non-computerized system is used.<br>

2.4 **Constraints:**<br>
* The system database used should be an open-source technology.
* The system should be implemented in Java Technology.
* The downtime of the system should be less than 10 min.
* RAM usages should not exceed 1024MB.
* This system software size should not exceed 1GB.

2.5 **Assumptions:** <br>
It is assumed that the optimum internet connectivity speed
will be more than 512 Kbps. If the bandwidth is less than
this then the transaction completion will take more time to
processed and be complete. <br>

The product is designed for both the Users and Library
Admin. It will be a helpful product in a very effective way as it
will reduce the tiresome workload from both Users and
Library Admin. <br>

 <br> <br> <br>
# **_SRS Chapter 3_**
## **_Functional and Non-Functional Requirements_**

### Functional Requirements:
1. **Sign in:** <br>
**As a** User <br>
**I want to** sign into a Library Management System <br>
**So that,** I can create an account in the Library Management System. <br>
**Confirmation/Acceptance:**
   * Users need to give a username and password.
   * Users also need to confirm the password.
   * If the password is wrong, a message will appear with “Miss Match Password”.

2. **Login:** <br>
**As a** User <br>
**I want to** log into a Library Management System <br>
**So that,** I can Access the system to borrow/add/return books from the system.  <br>
**Confirmation/Acceptance:**
   * Users need to input username and password
   * If the password is wrong, a message will appear with “Miss Match Password”.

3. **Search Book:** <br>
**As a** User <br>
**I want to** search book <br>
**So that,** I can find a book easily. <br>
**Confirmation/Acceptance:**
   * User can search in multiple ways.
   * An option named “Search by” will appear with multiple options containing book id, subject, title, author, ISBN.
   * User can choose any option and will get an input keyword option to search the way he/she chooses.
   * The book list will appear with the book information and also availability.

4. **Add Book:** <br>
**As a** User <br>
**I want to** add book <br>
**So that,** I can store the library with more books that can be useful for others. <br>
**Confirmation/Acceptance:**
   * User can edit book information with existing book id.
   * User can add books with the book information.
   * The book information will contain book subject, title, author name, copyright of the book, edition number, total pages, ISBN code number, number of copies, the name of the library.
   * The book id will automatically be generated by the system. 

5. **Borrow Book:** <br>
**As a** User <br>
**I want to** borrow book <br>
**So that,** I can take it with me to home other than study in the library. <br>
**Confirmation/Acceptance:**
   * User can borrow books with this function.
   * User can borrow by book id and member id.
   * User can see the current date and choose the return date from this function.

6. **Return Book:** <br>
**As a** User <br>
**I want to** return my borrowed book <br>
**So that,** others can borrow it after returning. <br>
**Confirmation/Acceptance:**
   * User can return books with this function.
   * User can return by book id and member id.

7. **Book List (Available and borrowed):**  <br>
**As a** User <br>
**I want to** check the book list to check the availability  <br>
**So that,** I can know the books I can borrow and also those I can’t. <br>
**Confirmation/Acceptance:**
   * Book list function will show all the books with information on a list.
   * The book information will contain book subject, title, author name, copyright of the book, edition number, total pages, ISBN code number, number of copies, the name of the library.

8. **Print Book List:** <br>
**As a** User <br>
**I want to** print book list <br>
So that, I can see the books I got and can keep evidence/records in pdf copy. <br>
**Confirmation/Acceptance:**
   * Print Book list will give an option to print the list.
   * Print book list can save the list in a pdf file.
   * This function also chooses the page style, page limit, etc.

9. **Remove Book:** <br>
**As a** User <br>
**I want to** remove book <br>
**So that,** I can edit the list of books by removing which book I don’t need. <br>
**Confirmation/Acceptance:**
   * Remove book option will be very simple. User can remove books just by entering the book id.

10. **Add Member:** <br>
**As a** User <br>
**I want to** add member <br>
**So that,** other people can access the library management system. <br>
**Confirmation/Acceptance:**
   * User can add a member with the member information.
   * The member information will contain member registration number, password, re-write password, name, email, major, valid date of a member.
   * The member id will automatically be generated by the system. 

11. **Remove Member:** <br>
**As a** User <br>
**I want to** remove member <br>
**So that,** I can remove people to shouldn’t access the system. <br>
**Confirmation/Acceptance:**
   * Remove member option will be as simple as remove book. User can remove a member just by entering the member id.

12. **Search Member:** <br>
**As a** User <br>
**I want to** search member <br>
**So that,** I can find out any user easily in the system. <br>
**Confirmation/Acceptance:**
   * User can search in multiple ways.
   * An option named “Search by” will appear with multiple options containing member id, name, email, Course major.
   * User can choose any option and will get an input keyword option to search the way he/she chooses.

13. **Edit Member:** <br>
**As a** User <br>
**I want to** edit member profile <br>
**So that,** I can change the name or password or subject. <br>
**Confirmation/Acceptance:**
   * User can edit member information with existing member id.
   * User can update the information.
   * The member information will contain member registration number, password, re-write password, name, email, major, valid date of a member.
   * The member id will automatically be generated by the system. 

14. **Print Member List:** <br>
**As a** User <br>
**I want to** print member list. <br>
**So that,** I can see the member list and can get evidence/record in hard copy. <br>
**Confirmation/Acceptance:**
   * Print member list will give an option to print the list.
   * Print member list can save the list in a pdf file.
   * This function also chooses the page style, page limit, etc.

15. **Menu Bar:** <br>
**As a** User <br>
**I want** a menu bar <br>
**So that,** I can see all my functions of my system in one place together and can access easily from one place. <br>
**Confirmation/Acceptance:**
   * Manu Bar option will help to maintain the system easily.
   * Manu bar has all the functions in one place with extra functions such as calculator and notepad.
   * Calculator and notepad added because of the importance of these tools for a student. They can calculate while reading and also can keep notes when needed. 

16. **About:** <br>
**As a** User <br>
**I want** an about option <br>
**So that,** I can store information about this system and collaborators.  <br>
**Confirmation/Acceptance:**
   * This function will show some information about the system and the collaborators of this system.

17. **Logout:** <br>
**As a** User <br>
**I want to** log out. <br>
**So that,** I can secure my account. <br>
**Confirmation/Acceptance:**
   * Users can logout just pressing the log out button.


### Non-Functional Requirements:
1. **Availability Requirement:** <br>
The system is available100% for the user and is used24 hrs a day and 365days a year. The system shall be operational 24 hours a day and 7 days a week.

2. **Efficiency Requirement:** <br>
 Mean Time to Repair (MTTR) –Even if the system fails, the system will be recovered back up within an hour or less.

3. **Accuracy:** <br>
The system should accurately provide real-time information taking into consideration various concurrency issues. The system shall provide 100% access reliability.

4. **Performance Requirement:** <br> 
The information is refreshed depending upon whether some update shave occurred or not in the application. The system shall respond to the member in not less than two seconds from the time of the request submittal. The system shall be allowed to take more time when doing large processing jobs. Responses to view information shall take no longer than 5seconds to appear on the screen.

5. **Reliability Requirement:** <br>
The system has to be 100% reliable due to the importance of data and the damages that can be caused by incorrect or incomplete data. The system will run 7 days a week, 24 hours a day. 
