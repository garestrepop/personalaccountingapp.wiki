The backend for this application use Spring Framework.

The application have the next architecture basically:

![image](https://github.com/garestrepop/personalaccountingapp/assets/25943162/6d1569d1-01db-42f8-829a-ed859db05ac9)

_From: https://gustavopeiretti.com/package-structure-spring-boot/_

To follow this architecture, I have been defined this structure:

**Persistence -> Repository**

![image](https://github.com/garestrepop/personalaccountingapp/assets/25943162/c7eacb99-1ab5-4d1a-8304-dd9a9aaaca93)

1. In persistence\entity folder is:  All class to communicate with the database entities. Each class implements the Annotations @Entity, @Table, @Column of JPA Spring Data.
2. In persistence\crud folder is:  All interfaces to each class of model.  Each interface extends of Spring Framework CrudRepository class. 
3. In persistence folder is: All Repository classes that implement CrudRepository class. Also, these classes use @Repository Annotation of JPA Spring Data. The Methods for each class are implements of Domain Repository (domain\repository folder).

**Domain -> Model and Services**

![image](https://github.com/garestrepop/personalaccountingapp/assets/25943162/ec435cad-5587-4d3e-958c-d645e536be8d)

**Web -> Controller**

![image](https://github.com/garestrepop/personalaccountingapp/assets/25943162/12f5ae3f-f94e-46ce-a923-6a9da8fa956c)


