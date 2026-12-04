# 02 — Understand the Spring Data JPA demo

This demo saves five `Customer` objects on startup and reads them back through a repository interface. JPA defines the entity and persistence APIs, Hibernate maps entities to database rows, and Spring Data JPA supplies the repository implementation. [Spring’s Accessing Data with JPA guide](https://spring.io/guides/gs/accessing-data-jpa/)

## 1. Map a customer to the database

`Customer` is a JPA entity with `id`, `firstName`, and `lastName` fields. `@Entity` marks the class as persistent. `@Id` marks its primary key, and `@GeneratedValue` lets Hibernate generate it when saving a new customer. JPA uses the protected no-argument constructor when it loads a row into a `Customer` object. [`Customer.java`](../src/main/java/com/example/accessingdatajpa/Customer.java)

With this demo’s default naming strategy, H2 exposes the table as `CUSTOMER` with `ID`, `FIRST_NAME`, and `LAST_NAME` columns. Spring Boot defaults to `create-drop` for the embedded H2 database in this demo, so Hibernate creates the schema at startup and drops it at shutdown. [Spring Boot database initialization reference](https://docs.spring.io/spring-boot/how-to/data-initialization.html)

## 2. Declare the repository methods

`CustomerRepository` extends `CrudRepository<Customer, Long>`. The two generic arguments identify the entity and the type of its ID. Spring Data JPA creates the repository bean at startup and provides inherited methods such as `save` and `findAll`. [`CustomerRepository.java`](../src/main/java/com/example/accessingdatajpa/CustomerRepository.java)

```java
public interface CustomerRepository extends CrudRepository<Customer, Long> {
    List<Customer> findByLastName(String lastName);
}
```

Spring Data derives the query for `findByLastName` from the entity’s Java property `lastName`. The inherited `findById(Long)` method returns an `Optional<Customer>`. [Spring Data JPA query methods](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)

## 3. Follow the startup queries

Spring injects the repository into the `CommandLineRunner` bean method. Run `./mvnw spring-boot:run` from `jpa-demo/` to see what the runner does against a fresh database. [`AccessingDataJpaApplication.java`](../src/main/java/com/example/accessingdatajpa/AccessingDataJpaApplication.java)

| Call | Result |
| --- | --- |
| `save(new Customer(...))` | Inserts each of the five demo customers. |
| `findAll()` | Reads all five customers. |
| `findById(jackId)` | Reads Jack Bauer using the ID generated when he was saved. |
| `findByLastName("Bauer")` | Reads Jack and Kim Bauer. |

To see the same last-name filter in SQL while the app is running, open the console using [Guide 01](01-h2-console-setup.md) and run the query below. `ORDER BY` makes the display order explicit.

```sql
SELECT ID, FIRST_NAME, LAST_NAME
FROM CUSTOMER
WHERE LAST_NAME = 'Bauer'
ORDER BY ID;
```

## 4. Run the repository test

The repository test uses `@DataJpaTest` to load JPA components and an embedded test database. It persists a customer with `TestEntityManager`, calls `findByLastName`, and checks the returned last name. [`CustomerRepositoryTests.java`](../src/test/java/com/example/accessingdatajpa/CustomerRepositoryTests.java)

```bash
./mvnw test
```
