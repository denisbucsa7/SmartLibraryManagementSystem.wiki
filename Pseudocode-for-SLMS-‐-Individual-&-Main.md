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

**User Class:**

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


