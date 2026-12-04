# 03 — Understand `CrudRepository` and write a derived query

## 1. Start with `CrudRepository`

`CrudRepository` is a Spring Data interface for common database operations. CRUD stands for create, read, update, and delete. When your repository extends it, you can call methods such as these. [`CrudRepository` API](https://docs.spring.io/spring-data/commons/reference/api/java/org/springframework/data/repository/CrudRepository.html)

| Method | What it does |
| --- | --- |
| `save(customer)` | Saves a new or existing customer. |
| `findById(id)` | Looks up a customer by ID. |
| `findAll()` | Reads all customers. |
| `deleteById(id)` | Deletes a customer by ID. |

## 2. See what `CustomerRepository` adds

```java
public interface CustomerRepository extends CrudRepository<Customer, Long> {
    List<Customer> findByLastName(String lastName);
}
```

`Customer` is the entity, and `Long` is the type of its ID. `CustomerRepository` inherits the methods above and declares `findByLastName` itself. There’s no `@Override` because `CrudRepository` has no `findByLastName` method. Spring Data JPA creates the repository object when the app starts, so you only need to write the method declaration. [`CustomerRepository.java`](../src/main/java/com/example/accessingdatajpa/CustomerRepository.java) · [Spring’s JPA guide](https://spring.io/guides/gs/accessing-data-jpa/)

## 3. Read the query from the method name

Read `findByLastName` as “find customers whose last name equals the value I pass in.” `findBy` introduces the filter, and `LastName` refers to the Java field `Customer.lastName`. Spring Data builds the query from those words. That’s what makes it a **derived query**. [`Customer.java`](../src/main/java/com/example/accessingdatajpa/Customer.java) · [Spring Data query method rules](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html)

```java
List<Customer> matches = repository.findByLastName("Bauer");
```

```text
findByLastName("Bauer")
│     │        └─ "Bauer" supplies the value for ?
│     └────────── LastName gives the condition last_name = ?
└──────────────── findBy starts a lookup with a WHERE clause

→ SELECT id, first_name, last_name FROM customer WHERE last_name = ?
```

In this demo, the list contains Jack Bauer and Kim Bauer. [`AccessingDataJpaApplication.java`](../src/main/java/com/example/accessingdatajpa/AccessingDataJpaApplication.java)

To see those results, run `./mvnw spring-boot:run` from `jpa-demo/` and look for `Customer found with findByLastName('Bauer')` in the logs.

## 4. Try a query with two fields

Add this declaration inside `CustomerRepository`.

```java
List<Customer> findByFirstNameAndLastName(String firstName, String lastName);
```

In the demo runner, after the customers have been saved, call the method with the first name and last name in that order.

```java
repository.findByFirstNameAndLastName("Jack", "Bauer")
        .forEach(customer -> logger.info("{}", customer));
```

### How this becomes SQL

```text
┌──────────────────────────────────────────────────────┐
│ Java method call                                     │
│ findByFirstNameAndLastName("Jack", "Bauer")          │
│ │     │        │  │        │       └─ 2nd ?          │
│ │     │        │  │        └─ 1st ?                  │
│ │     │        │  └─ last_name = ?                   │
│ │     │        └─ Both conditions must match         │
│ │     └─ first_name = ?                              │
│ └─ Starts a lookup with a WHERE clause               │
└──────────────────────────────────────────────────────┘
    │ Spring Data builds a query from the name
    ▼
┌──────────────────────────────────────────────────────┐
│ JPQL uses the Java entity and fields                 │
│ SELECT c FROM Customer c                             │
│ WHERE c.firstName = :firstName                       │
│   AND c.lastName = :lastName                         │
└──────────────────────────────────────────────────────┘
    │ Hibernate maps the entity and fields
    ▼
┌──────────────────────────────────────────────────────┐
│ SQL uses the database table and columns              │
│ SELECT id, first_name, last_name                     │
│ FROM customer                                        │
│ WHERE first_name = ? AND last_name = ?               │
└──────────────────────────────────────────────────────┘
    │ Hibernate binds the arguments in order
    ▼
┌──────────────────────────────────────────────────────┐
│ Values sent with the SQL                             │
│ 1st ?  →  "Jack"                                     │
│ 2nd ?  →  "Bauer"                                    │
└──────────────────────────────────────────────────────┘
```

The SQL is shown without a table alias. In the demo, H2 finds one row that matches both conditions and Hibernate returns it as a `Customer` object for Jack Bauer. [Spring Data JPA query creation](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html) · [Spring Boot’s Hibernate naming strategy](https://docs.spring.io/spring-boot/how-to/data-access.html#howto.data-access.configure-hibernate-naming-strategy)

## 5. Check the method name if startup fails

- `findByLastName(String name)` works. Changing the parameter name leaves the `LastName` part of the method name intact.
- `abc(String lastName)` fails as a derived query because `Customer` has no `abc` field.
- `findByFirstNameLastName(...)` fails because Spring Data treats the words after `By` as a property expression. Use `And` to ask for two separate filters. [Spring Data property expressions](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html#repositories.query-methods.query-property-expressions)
