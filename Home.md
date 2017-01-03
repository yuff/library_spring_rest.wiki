1. Book <--> User @ManyToMany, join with table BORROWS,
when add user to book, then save book, the join table not update, the reason is that previously use BOOKS table as inverse column. change user_id to inverse column, it worked!

// from http://docs.jboss.org/hibernate/orm/4.3/manual/en-US/html/ch07.html
Changes made only to the inverse end of the association are not persisted. This means that Hibernate has two representations in memory for every bidirectional association: one link from A to B and another link from B to A. This is easier to understand if you think about the Java object model and how a many-to-many relationship in Javais created:

    book.getUsers().add(user);           // The category now "knows" about the relationship
    user.getBooks().add(book);      // The item now "knows" about the relationship

    session.persist(user);                   // The relationship won't be saved!
    session.persist(book);               // The relationship will be saved


2. the implement of custom repository name of BookRepository should be BookRepository + Impl
details：https://docs.spring.io/spring-data/jpa/docs/current/reference/html/#repositories.core-concepts
should add @Transactional annotation, or there will be javax.persistence.TransactionRequiredException: No EntityManager with actual transaction available for current thread(Why exactly here?)

