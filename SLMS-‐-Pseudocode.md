# Individual Pseudocode:

## Book Class:

CLASS Book
    PRIVATE
         id: Integer
         title : String
         author : String
         status : BookStatus

    CONSTRUCTOR Book(i, t, a)
         id <- i
         title <- t
         author <- a
         status <- Available
    END CONSTRUCTOR

    FUNCTION getID()
        RETURN id
    END FUNCTION

    FUNCTION getTitle()
        RETURN title
    END FUNCTION

    FUNCTION getAuthor()
        RETURN author
    END FUNCTION

    FUNCTION getStatus()
        RETURN status
    END FUNCTION

    PROCEDURE setStatus(newStatus)
        status <- newStatus
    END PROCEDURE 

    FUNCTION getStatusString()
        IF status = Available THEN
            RETURN "AVAILABLE"
        ELSE IF status = Borrowed THEN
            RETURN "Borrowed"
        ELSE
            RETURN "Reserved"
        END IF
    END FUNCTION
END CLASS

## Notification Class: 

CLASS Notification
    PRIVATE
        message : String

    CONSTRUCTOR Notification(msg)
        message <- msg
    END CONSTRUCTOR

    PROCEDURE send()
        DISPLAY "Notification: " + message
    END PROCEDURE
END CLASS

## User Class (Abstract): 

ABSTRACT CLASS User
    PROTECTED 
        id : Integer
        name : String
        email : String
        password : String

    CONSTRUCTOR User(i, n, e, p)
        id <- i
        name <- n
        email <- e
        password <- p
    END CONSTRUCTOR

    FUNCTION authenticate(inputEmail, inputPassword)
         RETURN email = inputEmail AND password = inputPassword
    END FUNCTION

    PROCEDURE login()
        DISPLAY name + "logged in"
    END PROCEDURE

    PROCEDURE logout()
        DISPLAY name + "logged out"
    END PROCEDURE

    ABSTRACT PROCEDURE showMenu()
END CLASS

## Member Class (Inherits User):

CLASS Member EXTENDS User
    PRIVATE
         borrowedBooks : List of Integer
         borrowedDays : List of Integer
         borrowedDates : List of DateTime
         reservedBooks : List of Integer
         reservationDays : List of Integer

    FRIEND CLASS LibrarySystem

    FUNCTION canBorrow()
         RETURN size of borrowedBooks < limit
    END FUNCTION

    PROCEDURE borrowBook(bookId)
         ADD bookId TO borrowedBooks
         ADD 0 TO borrowedDays
         ADD CURRENT_DATE TO borrowedDates
    END PROCEDURE

    PROCEDURE returnBook(bookId)
         FIND bookId IN borrowedBooks
         REMOVE bookId FROM borrowedBooks
         REMOVE corresponding days FROM borrowedDays
    END PROCEDURE

    PROCEDURE reserveBook(bookId)
         ADD bookId TO reservedBooks
         ADD 0 TO reservationDays
    END PROCEDURE

    PROCEDURE incrementDays()
         FOR EACH day IN borrowedDays
             day <- day + 1
         END FOR
    END PROCEDURE

    PROCEDURE incrementReservationDays()
         FOR EACH day IN reservationDays
             reservationDays[i] <- reservationDays[i] + 1
         END FOR
    END PROCEDURE

    PROCEDURE checkOverdue()
         FOR i = 0 TO size of BorrowedBooks - 1
            IF borrowedDays[i] > LOAN_DAYS - 1 THEN
               DISPLAY "Reminder: Book ID " + borrowedBooks[i] + " is overdue tomorrow"
            END IF
            IF borrowedDays[i] > LOAN_DAYS THEN
               CREATE Notification("Book ID " + borrowedBooks[i] + " is overdue")
               CALL send() ON Notification
            END IF 
         END FOR
    END PROCEDURE

    PROCEDURE showMenu()
         DISPLAY "Member menu: Search | Borrow | Return"
    END PROCEDURE
END CLASS

## Library System Class:

CLASS LibrarySystem
     PRIVATE
          books : List of Book
          borrowLimit : Integer
          latePenalty : Decimal

     CONSTRUCTOR LibrarySystem()
          borrowLimit <- MAX_BORROW
          latePenalty <- 2.0
     END CONSTRUCTOR

     PROCEDURE setBorrowLimit(limit)
          borrowLimit <- limit
     END PROCEDURE

     FUNCTION getBorrowLimit()
          RETURN borrowLimit
     END FUNCTION

     PROCEDURE setLatePenalty(penalty)
         latePenalty <- penalty
     END PROCEDURE 

     PROCEDURE addBook(id, title, author)
          CREATE Book(id, title, author)
          ADD Book TO books
     END PROCEDURE

     PROCEDURE removeBook(id)
          FIND book WITH id IN books
          REMOVE Book FROM books
     END PROCEDURE

     PROCEDURE searchBook(query)
          FOR EACH book IN books
              IF book.title = query OR book.author = query THEN
                 DISPLAY "Found: " + book.title + " by " + book.author + " | Status: " + book.getStatusString()
                 RETURN
              END IF 
          END FOR
          DISPLAY "Book not found"
     END PROCEDURE

     PROCEDURE borrowBook(member, bookId)
          FIND book WITH bookId IN books
          IF book.getStatus() = Available AND member.canBorrow(borrowLimit) THEN
              book.setStatus(Borrowed)
              member.borrowBook(bookId)

              SET borrowDate <- CURRENT_DATE
              SET dueDate <- borrowDate + LOAN_DAYS

              CREATE Notification("Book borrowed successfully. Due date: " + dueDate)
              CALL send() ON Notification
          ELSE 
              DISPLAY "Borrow failed"
          END IF
     END PROCEDURE 

     PROCEDURE returnBook(member, bookId)
          FIND book WITH BookId IN books
          book.setStatus(Available)
          member.returnBook(bookId)
          DISPLAY "Book returned successfully"
     END PROCEDURE

     PROCEDURE reserveBook(member, bookId)
          FIND book WITH BookId IN books
          IF book.getStatus() = Borrowed THEN
               book.setStatus(Reserved)
               member.reserveBook(bookId)
               DISPLAY "Book reserved (expires in 3 days)"
          ELSE 
               DISPLAY "Reservation failed"
          END IF 
     END PROCEDURE

     PROCEDURE checkReservationExpiry(member)
          FOR i = 0 TO size of member.reservedBooks -1
             IF member.reservationDays[i] >= RESERVATION_DAYS THEN
                 SET expiredBookId <- member.reservedBooks[i]
                 FIND book WITH expiredBookId IN books
                 book.setStatus(Available)
                 CREATE Notification("Reservation expired for Book ID " + expiredBookId)
                 CALL send() ON Notification
                 REMOVE expiredBookId FROM member.reservedBooks
                 REMOVE corresponding day FROM member.reservationDays
                 i <- i - 1
             END IF
          END FOR
     END PROCEDURE

     PROCEDURE generateOverdueReport(member)
           FOR i = 0 TO size(member.borrowedBooks) -1
               IF member.borrowedDays[i] > LOAN_DAYS THEN
                  overdueDays <- memberborrowedDays[i] - LOAN_DAYS
                  fine <- overdueDays * latePenalty
                  CREATE Notification("Book ID: " + member.borrowedBooks[i] + " is overdue. Fine: GBP" + fine)
                  CALL send() ON Notification
              END IF
           END FOR 
     END PROCEDURE
END CLASS

## Librarian Class (Inherits User): 

CLASS Librarian EXTENDS User

    PROCEDURE addBook(system, id, title, author)
          CALL system.addBook(id, title, author)
    END PROCEDURE

    PROCEDURE removeBook(system, id)
          CALL system.removeBook(id)
    END PROCEDURE

    PROCEDURE viewOverdueReport(system, member)
          CALL system.generateOverdueReport(member)
    END PROCEDURE

    PROCEDURE showMenu()
         DISPLAY "Librarian Menu: Add | Remove | View Reports"
    END PROCEDURE
END CLASS

## Administrator Class (Inherits User):

CLASS Administrator EXTENDS User

     PROCEDURE setBorrowLimit(system, limit)
         CALL system.setBorrowLimit(limit)
     END PROCEDURE

     PROCEDURE setLatePenalty(system, penalty)
         CALL system.setLatePenalty(penalty)
     END PROCEDURE

     PROCEDURE showRules(system)
         DISPLAY "BorrowLimit: " + system.borrowLimit()
     END PROCEDURE

     PROCEDURE showMenu()
         DISPLAY "Administrator menu: Manage Users | Set Rules"
     END PROCEDURE

     PROCDURE addUser(system, user)
         CALL system.addUser(user)
     END PROCEDURE

     PROCDURE removeUser(system, userId)
         CALL system.removeUser(userId)
     END PROCEDURE

     PROCDURE viewUsers(system)
         CALL system.listUsers()
     END PROCEDURE
END CLASS


PROGRAM main

    CREATE LibrarySystem library

    CALL library.addBook(1, "A Tour of C++", "Bjarne Stroustrup")
    CALL library.addBook(2, "Object-Oriented Thought Process", "Matt Weisfeld")
    CALL library.addBook(3, "Data Structures", "Mark Allen Weiss")

    CREATE Member m1 (101, "Denis B", "denisb@gmail.com", "4321")
    CREATE Librarian l1 (201, "Ian Visnevschi", "ianv@gmail.com", "1234")
    CREATE Administrator admin (301, "Admin", "admin@gmail.com", "9999")

    CALL library.addUser(m1)
    CALL library.addUser(l1)
    CALL library.addUser(admin)

    DISPLAY "Library System Login"
    DISPLAY "1. Member"
    DISPLAY "2. Librarian"
    DISPLAY "3. Administrator"

    INPUT roleChoice

    IF roleChoice = 1 THEN
        INPUT email
        INPUT password
        IF m1.authenticate(email, password) THEN
            CALL m1.login()
            REPEAT
                CALL m1.showMenu()
                DISPLAY "1 Search Book"
                DISPLAY "2 Borrow Book"
                DISPLAY "3 Return Book"
                DISPLAY "4 Reserve Book"
                DISPLAY "0 Logout"

                INPUT choice

                IF choice = 1 THEN
                    INPUT query
                    CALL library.searchBook(query)
                ELSE IF choice = 2 THEN
                    INPUT bookId
                    CALL library.borrowBook(m1, bookId)
                    FOR i = 1 TO 15
                         CALL m1.incrementDays()
                    END FOR
                ELSE IF choice = 3 THEN
                    INPUT bookId
                    CALL library.returnBook(m1, bookId)
                ELSE IF choice = 4 THEN
                    INPUT bookId
                    CALL library.reserveBook(m1, bookId)
                    FOR i = 1 TO 15
                         CALL m1.incrementReservationDays()
                    END FOR
                END IF
            UNTIL choice = 0
            CALL m1.logout()
        END IF
    END IF

    IF roleChoice = 2 THEN
        INPUT email
        INPUT password
        IF l1.authenticate(email, password) THEN
            CALL l1.login()
            REPEAT
                CALL l1.showMenu()
                DISPLAY "1 Add Book"
                DISPLAY "2 Remove Book"
                DISPLAY "3 View Overdue Report"
                DISPLAY "0 Logout"
                INPUT choice
                IF choice = 1 THEN
                    INPUT id
                    INPUT title
                    INPUT author
                    CALL l1.addBook(library, id, title, author)
                ELSE IF choice = 2 THEN
                    INPUT id
                    CALL l1.removeBook(library, id)
                ELSE IF choice = 3 THEN
                    CALL l1.viewOverdueReport(library, m1)
                END IF
            UNTIL choice = 0
            CALL l1.logout()
        END IF
    END IF

    IF roleChoice = 3 THEN
        INPUT email
        INPUT password
        IF admin.authenticate(email, password) THEN
            CALL admin.login()
            REPEAT
                CALL admin.showMenu()
                DISPLAY "1 Set Borrow Limit"
                DISPLAY "2 Set Late Penalty"
                DISPLAY "3 View Users"
                DISPLAY "4 Add User"
                DISPLAY "5 Remove User"
                DISPLAY "0 Logout"

                INPUT choice
                IF choice = 1 THEN
                    INPUT limit
                    CALL admin.setBorrowLimit(library, limit)
                ELSE IF choice = 2 THEN
                    INPUT penalty
                    CALL admin.setLatePenalty(library, penalty)
                ELSE IF choice = 3 THEN
                    CALL admin.viewUsers(library)
                ELSE IF choice =4 THEN
                   OUTPUT "Enter User ID"
                INPUT id

                OUTPUT "Enter Name"
                INPUT name

                OUTPUT "Enter Email"
                INPUT email

                OUTPUT "Enter Password"
                INPUT password

                OUTPUT "Select Role (1 = Member, 2 = Librarian)"
                INPUT role
                IF role = 1 THEN
                    CREATE Member using id, name, email, password
                    ADD Member to library system
                    OUTPUT "Member added successfully"
                ELSE IF role = 2 THEN
                    CREATE Librarian using id, name, email, password
                    ADD Librarian to library system
                    OUTPUT "Librarian added successfully"
                ELSE
                    OUTPUT "Invalid role"
                END IF

            ELSE IF choice = 5 THEN
                OUTPUT "Enter User ID to remove"
                INPUT userId
                REMOVE user from System using userId
                OUTPUT "User removed if ID only exists"
            END IF
        UNTIL choice = 0
        DISPLAY "Administrator logged out"

       END IF      
            UNTIL choice = 0
            CALL admin.logout()
        END IF
    END IF
    DISPLAY "System closed"
END PROGRAM