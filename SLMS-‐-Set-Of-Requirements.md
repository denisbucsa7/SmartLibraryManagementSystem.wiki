There must be non functional and functional requirements within this system library management system.

## FUNCTIONAL:

- The system will allow three user roles: Member, Librarian and Administrator.
- The system will allow users to log in and log out securely.
- The system will allow members to search for books by title and author.
- The system will display the current status of a book (Available, Borrowed, or Reserved).
- The system will allow a member to borrow a book if: 
    - The book is Available
    - The member has not gone over the maximum borrow limit (Up to 5 books)
- The system will record the date a book is borrowed for accurate calculation.
- The system will calculate and display the due date when a book is borrowed.
- The system will calculate fines based on the number of days passed and the due date.
- The system will allow members to return borrowed books.
- The system will automatically update a books status to Borrowed when it is Borrowed.
- The system will automatically update a books status to Available when returned.
- The system will allow members to reserve a book that is currently borrowed.
- The system will expire reservations after 3 days if not collected.
- The system will mark a book as Overdue if it has gone over the allowed loan period (up to 14 days).
- The system will send reminders for books due tomorrow.
- The system will allow librarians to:
    - Add books to the library 
    - Remove books from the system
    - Handle borrowing and reservation requests
    - Make reports on the list of overdue books 
- The system will allow Administrators to:
    - Set the maximum borrowing limit
    - Set the late penalty per day
    - Manage member and librarian accounts
- The system will set rules around members not borrowing more than the allowed limit.
- The system will send members notifications for due dates, overdue books or available reservations.
- The system will format fines clearly to 2 decimal places.


## NON-FUNCTIONAL:

- The system will implement role based access control to restrict actions based on the user (Member, Librarian or Administrator.
- The system will respond to borrowing, returning, and searching operations within 2-3 seconds.
- The system will maintain data integrity by ensuring book status updates are consistent.
- The system will be flexible and object oriented to support any future expansion (Adding Loan or Notification Classes).
- The system will be user friendly with clear menu options for each role.
- The system will be reliable and prevent any unauthorised access to protect user data.
- The system will support any scalability to handle the increasing number of books and users without major redesign.
- The system will follow secure programming practices to protect user credentials.
- The system will send overdue reminders and notifications to improve user experience.
- The system will allow days to pass by for testing overdue books and reservation expiry.
- The system will provide menus per user role for clarity and maintainability.