# Individual Pseudocode:

**Book Class:**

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

**User Class (Abstract):**

ABSTRACT CLASS User
    PROTECTED 
        id : Integer
        name : String
        email : String
        password : String

    CONSTRUCTOR User(i, n, n, p)
        id <- i
        name <- n
        email <- e
        password <- p
    END CONSTRUCTOR

    PROCEDURE login()
        DISPLAY name + "logged in"
    END PROCEDURE

    PROCEDURE logout()
        DISPLAY name + "logged out"
    END PROCEDURE

    ABSTRACT PROCEDURE showMenu()
END CLASS

**Member Class (Inherits User):**

CLASS Member EXTENDS User
    PRIVATE
         borrowedBooks : List of Integer
         borrowedDays : List of Integer
         reservedBooks : List of Integer

    FUNCTION canBorrow()
         IF size of borrowedBooks < MAX_BORROW THEN
            RETURN TRUE
         ELSE 
            RETURN FALSE
         END IF 
    END FUNCTION

    PROCEDURE borrowBook(bookId)
         ADD bookId TO borrowedBooks
         ADD 0 TO borrowedDays
    END PROCEDURE

    PROCEDURE returnBook(bookId)
         FIND bookId IN borrowedBooks
         REMOVE bookId FROM borrowedBooks
         REMOVE corresponding days FROM borrwedDays
    END PROCEDURE

    PROCEDURE reserveBook(bookId)
         ADD bookId TO reservedBooks
    END PROCEDURE

    PROCEDURE incrementDays()
         FOR EACH day IN borrowedDays
             day <- day + 1
         END FOR
    END PROCEDURE

    PROCEDURE checkOverdue()
         FOR EACH borrowed book
             IF borrowedDays > LOAN_DAYS THEN
                 DISPLAY "Book is overdue"
             END IF
         END FOR
    END PROCEDURE

    PROCEDURE showMenu()
         DISPLAY "Member menu"
    END PROCEDURE
END CLASS

**Librarian Class (Inherits User): **

CLASS Librarian EXTENDS User

    PROCEDURE addBook()
          DISPLAY "Book added"
    END PROCEDURE

    PROCEDURE removeBook()
          DISPLAY "Book removed"
    END PROCEDURE

    PROCEDURE showMenu()
         DISPLAY "Librarian Menu"
    END PROCEDURE
END CLASS

**Administrator Class (Inherits User):**

CLASS Administrator EXTENDS User
     PRIVATE
         borrowLimit : Integer
         latePenalty : Decimal

     CONSTRUCTOR
         borrowLimit <- MAX_BORROW
         latePenalty <- 2.0
     END CONSTRUCTOR

     PROCEDURE setBorrowLimit(limit)
         borrowLimit <- limit
     END PROCEDURE

     PROCEDURE setLatePenalty(penalty)
         latePenalty <- penalty
     END PROCEDURE

     PROCEDURE showRules()
         DISPLAY borrowLimit
         DISPLAY latePenalty
     END PROCEDURE

     PROCEDURE showMenu()
         DISPLAY "Administrator menu"
     END PROCEDURE
END CLASS

**Library System Class:**

CLASS LibrarySystem
     PRIVATE
          books : List of Book

     PROCEDURE addBook(id, title, author)
          CREATE new Book
          ADD book to books
     END PROCEDURE

     PROCEDURE removeBook(id)
          FIND book WITH id
          REMOVE book FROM books
     END PROCEDURE

     PROCEDURE searchBook(title)
          FOR EACH book IN books
              IF book.title = title THEN
                  DISPLAY book title AND status
                  RETURN
              END IF 
          END FOR
          DISPLAY "Book not found"
     END PROCEDURE

     PROCEDURE borrowBook(member, bookId)
          FIND book BY id
          IF book IS Available AND member canBorrow THEN
              SET bookStatus TO Borrowed
              CALL member.borrowBook(bookId)
              DISPLAY success message box
          ELSE 
              DISPLAY failure message box
          END IF
     END PROCEDURE 

     PROCEDURE returnBook(member, bookId)
          FIND book BY id
          SET bookStatus TO Available
          CALL member.returnBook(bookId)
          DISPLAY success message box
     END PROCEDURE

     PROCEDURE reserveBook(member, bookId)
          FIND book BY id
          IF bookStatus = Borrowed THEN
               SET bookStatus TO Reserved
               CALL member.reserveBook(bookId)
               DISPLAY reservation message box
          ELSE 
               DISPLAY failure message box
          END IF 
     END PROCEDURE
END CLASS

     




