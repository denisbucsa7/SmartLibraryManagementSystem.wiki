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