# 01 — Set up the H2 console

The H2 console is a browser-based SQL client for local development. You can use it with the demo’s in-memory H2 database or connect to MySQL with the MySQL JDBC driver. [Spring Boot H2 console reference](https://docs.spring.io/spring-boot/4.0/reference/data/sql.html#data.sql.h2-web-console), [H2 console tutorial](https://www.h2database.com/html/tutorial.html#starting_and_using_the_h2_console)

## 1. Add the Spring Boot dependencies

In another Spring Boot 4 Maven app, add these dependencies inside `<dependencies>` to provide a servlet-based web server and the H2 console. The demo already includes both. [Demo `pom.xml`](../pom.xml)

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-h2console</artifactId>
</dependency>
```

## 2. Configure the in-memory database

Use these settings for the in-memory database. [Demo `application.properties`](../src/main/resources/application.properties)

```properties
spring.h2.console.enabled=true
spring.datasource.url=jdbc:h2:mem:customers
server.address=127.0.0.1
```

`spring.h2.console.enabled` registers the console at `/h2-console/`. The datasource URL gives the in-memory database the name `customers`, which you’ll also enter in the console. `server.address` binds the entire HTTP app to local loopback. In an app deployed to other environments, enable the console through a local profile such as `application-local.properties`.

## 3. Connect and inspect the customer table

Run `./mvnw spring-boot:run` from `jpa-demo/` and keep it running. Open the [local H2 console](http://127.0.0.1:8080/h2-console/) and connect with the following settings.

| Console field | Value |
| --- | --- |
| Driver Class | `org.h2.Driver` |
| JDBC URL | `jdbc:h2:mem:customers` |
| User Name | `sa` |
| Password | Leave blank |

Run this query in the console. A fresh run returns five customers.

```sql
SELECT ID, FIRST_NAME, LAST_NAME
FROM CUSTOMER
ORDER BY ID;
```

## 4. Connect the console to MySQL

If your application already uses MySQL, keep its existing `spring.datasource.url`, username, and password. Enable the console with `spring.h2.console.enabled=true` in your local configuration. The application needs MySQL Connector/J (`com.mysql:mysql-connector-j`) on its runtime classpath. [MySQL Connector/J documentation](https://dev.mysql.com/doc/connector-j/en/connector-j-usagenotes-connect-drivermanager.html)

| Console field | Value |
| --- | --- |
| Driver Class | `com.mysql.cj.jdbc.Driver` |
| JDBC URL | Your app’s MySQL URL, including any configured options |
| User Name and Password | Your MySQL account credentials |

For the IPv6 loopback example, the URL starts with `jdbc:mysql://[::1]:3307/todosdb`. The console opens its own JDBC connection from the running app, so use an address that the app can reach. After connecting, run `SHOW TABLES;` to list tables in the selected MySQL database. [MySQL JDBC URL syntax](https://dev.mysql.com/doc/connector-j/en/connector-j-reference-jdbc-url-format.html)

## 5. Troubleshoot common issues

| Symptom | What to check |
| --- | --- |
| `/h2-console/` returns 404 | Confirm the app is running with both web dependencies and `spring.h2.console.enabled=true`. |
| The H2 console shows no customer table | Check that the URL is exactly `jdbc:h2:mem:customers` and that startup finished seeding the database. |
| A driver is unsuitable for the URL | Pair `org.h2.Driver` with `jdbc:h2:` and `com.mysql.cj.jdbc.Driver` with `jdbc:mysql:`. |
| Hibernate reports `No JTA platform available` | The demo uses local transactions with a single database. This is an informational startup message. |
