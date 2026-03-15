There must be non functional and functional requirements within this system library management system.

## FUNCTIONAL:

- The system will allow three user roles: Member, Librarian and Administrator.
- The system will allow users to log in and log out using their email and password.
- The system will allow members to search for books by title or author.
- The system will display the current status of a book (Available, Borrowed, or Reserved).
- The system will allow a member to borrow a book if: 
    - The book is Available
    - The member has not gone over the maximum borrow limit.
- The system will limit the number of books a member can borrow to five.
- The system will record the date a book is borrowed.
- The system will calculate and display the due date when a book is borrowed.
- The system will calculate fines for overdue books when generating overdue reports.
- The system will allow members to return borrowed books.
- The system will automatically update a books status to Borrowed when it is Borrowed.
- The system will automatically update a books status to Available when returned.
- The system will allow members to reserve a book that is currently borrowed.
- The system will track reservation duration and expire reservations after 3 days.
- The system will mark a book as Overdue if it has gone over the allowed loan period (up to 14 days).
- The system will send reminders for books due tomorrow.
- The system will allow librarians to:
    - Add books to the library 
    - Remove books from the system
    - View reports on overdue books
    - Make reports on the list of overdue books 
- The system will allow Administrators to:
    - Set the maximum borrowing limit
    - Set the late penalty per day
    - View registered users in the system
- The system will set rules around members not borrowing more than the allowed limit.
- The system will send notifications for overdue books and expired reservations.
- The system will format fines clearly to 2 decimal places.


## NON-FUNCTIONAL:

- The system will implement role based access control to restrict actions based on the user (Member, Librarian or Administrator).
- The system will respond to borrowing, returning, and searching operations within 2-3 seconds.
- The system will maintain data integrity by ensuring book status updates are consistent.
- The system will be flexible and object oriented to support any future expansion (Adding Loan or Notification Classes).
- The system will be user friendly with clear menu options for each role.
- The system will be reliable and prevent any unauthorised access to protect user data.
- The system will support any scalability to handle the increasing number of books and users without major redesign.
- The system will require authentication before users can access system features.
- The system will send overdue reminders and notifications to improve user experience.
- The system will allow days to pass by for testing overdue books and reservation expiry.
- The system will provide menus per user role for clarity and maintainability.