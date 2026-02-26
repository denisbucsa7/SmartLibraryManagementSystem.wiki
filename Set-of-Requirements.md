There must be non functional and functional requirements within this system library management system.

FUNCTIONAL:

- The system will allow three user roles: Member, Librarian and Administrator.
- The system will allow users to log in and log out securely.
- The system will allow members to search for books by title.
- The system will display the current status of a book (Available, Borrowed, or Reserved).
- The system will allow a member to borrow a book if: 
    - The book is Available
    - The member has not gone over the maximum borrow limit (Up to 5 books)
- The system will allow members to return borrowed books.
- The system will automatically update a books status to Borrowed when it is Borrowed.
- The system will automatically update a books status to Available when returned.
- The system will allow members to reserve a book that is currently borrowed.
- The system will mark a book as Overdue if it has gone over the allowed loan period (up to 14 days).
- The system will allow librarians to:
    - Add books to the library 
    - Remove books from the system
- The system will allow Administrators to:
    - Set the maximum borrowing limit
    - Set the late penalty per day
- The system will enforce the rule that a member cannot borrow more than the allowed limit.


NNON-FUNCTIONAL:

- The system will implement role based access control to restrict actions based on the user (Member, Librarian or Administrator.
- The system will respond to borrowing, returning, and searching operations within 2-3 seconds.
- The system will maintain data integrity by ensuring book status updates are consistent.
- The system will be flexible and object oriented to support any future expansion (Adding Loan or Notification Classes).
- The system will be user friendly with clear menu options for each role.
- The system will be reliable and prevent any unauthorised access to protect user data.
- The system will support any scalability to handle the increasing number of books and users without major redesign.
- The system will follow secure programming practices to protect user credentials.