The backend for this application use Spring Framework.

The application have the next structure:

1. In persistence/entity folder is:  All class to communicate with the database entities. Each class implements the Annotations @Entity, @Table, @Column of JPA Spring Data.
2. In persistence/crud folder is:  All interfaces to each class of model.  Each interface extends of Spring Framework CrudRepository class. 
3. In persistence folder is: All Repository classes that implement CrudRepository class. Also, these classes use @Repository Annotation of JPA Spring Data.



