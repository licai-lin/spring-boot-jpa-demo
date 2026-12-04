# Spring Boot customer repository demo

This Java demo uses Spring Data JPA and Hibernate to save and query customers in an in-memory H2 database. The app serves the H2 web console so you can inspect the same data in your browser.

## Run the demo

From the `jpa-demo/` directory, use JDK 17 or later and run `./mvnw spring-boot:run` (`.\mvnw.cmd spring-boot:run` on Windows). The app seeds five customers and logs the results of its repository queries. While the app is running, open the [local H2 console](http://127.0.0.1:8080/h2-console/).

| Console field | Value |
| --- | --- |
| Driver Class | `org.h2.Driver` |
| JDBC URL | `jdbc:h2:mem:customers` |
| User Name | `sa` |
| Password | Leave blank |

You can find the JDBC URL under `spring.datasource.url` in [`src/main/resources/application.properties`](src/main/resources/application.properties).

After connecting, run `SELECT * FROM CUSTOMER ORDER BY ID;`. The database is recreated on each run.

Run `./mvnw test` to test the repository or `./mvnw clean verify` to build and verify the executable JAR in `target/`.

## OpenAPI documentation

With the demo running, open [Swagger UI](http://127.0.0.1:8080/swagger-ui.html) or the generated [OpenAPI JSON](http://127.0.0.1:8080/docs).

## Guides

1. [Set up the H2 console](docs/01-h2-console-setup.md) — Configure the console, inspect the H2 table, and connect to a MySQL database from the same UI.
2. [Understand the Spring Data JPA demo](docs/02-jpa.md) — Follow the customer entity, repository methods, startup queries, and repository test.
3. [Understand `CrudRepository` and write a derived query](docs/03-customer-repository-derived-query.md) — See what `CustomerRepository` inherits and try a query that filters by two fields.
4. [Use Swagger UI and OpenAPI](docs/004-springdoc-openapi.md) — Find the local URLs and configure the paths for the browser UI and JSON specification.
