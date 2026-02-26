Individual Pseudocode:

Book Class:

CLASS Book
    PRIVATE
         id: Integer
         title : String
         author : String
         status : BookStatus

    CONSTRUCTOR Book(i, t, a)
         id = i
         title = t
         author = a
         status = Available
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
        status = newStatus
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

User Class:

