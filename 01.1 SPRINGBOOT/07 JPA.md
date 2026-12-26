


## What it means

**JPA (Jakarta Persistence API)** is the Java standard for mapping Java objects to database tables and querying them without writing JDBC boilerplate.

**Spring JPA** here means **Spring Data JPA**: Spring’s layer on top of JPA. In this app, Hibernate is the JPA implementation that talks to the database.

- JPA defines the rules: entity, id, persistence, queries.
- Hibernate executes those rules as SQL.
- Spring Data JPA creates repository implementations and wires them into the Spring container.

## What it does

- Maps `ToDoVO` objects to rows in a table.
- Saves, finds, and deletes todos through repository methods.
- Generates SQL from entity mapping, method names, or JPQL.
- Creates/updates the table from the entity on startup (`ddl-auto=update`).

## Problems it solves

Without JPA, each DB call needs JDBC: open connection, write SQL, map `ResultSet` to objects, close resources, handle SQL exceptions.

Spring JPA removes that:

- No hand-written CRUD SQL for `save`, `findById`, `findAll`, `deleteById`.
- No manual object-to-row mapping.
- Same repository code works against H2 now; switching DB is mostly config.
- Query mistakes in derived method names fail at startup instead of at first request.