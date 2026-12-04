# 004 — Use Swagger UI and OpenAPI

The demo uses `springdoc-openapi-starter-webmvc-ui` 3.2.1 with Spring Boot 4.2.0. The starter serves both the interactive Swagger UI page and the generated OpenAPI JSON. [Maven configuration](../pom.xml) · [Springdoc compatibility matrix](https://springdoc.org/faq.html#what-is-the-compatibility-matrix-of-springdoc-openapi-with-spring-boot)

## Open the documentation

From `jpa-demo/`, start the app with `./mvnw spring-boot:run`.

| Resource | URL in this demo | Springdoc default |
| --- | --- | --- |
| Swagger UI | [http://127.0.0.1:8080/swagger-ui.html](http://127.0.0.1:8080/swagger-ui.html) | `/swagger-ui.html` |
| OpenAPI JSON | [http://127.0.0.1:8080/docs](http://127.0.0.1:8080/docs) | `/v3/api-docs` |

The demo runs customer repository queries at startup. Swagger UI will show an empty operations list until there are REST endpoints to document.

## Configure the paths

The demo sets the optional `springdoc.api-docs.path` property in [`application.properties`](../src/main/resources/application.properties). If you omit it, the OpenAPI JSON uses the default URL, [http://127.0.0.1:8080/v3/api-docs](http://127.0.0.1:8080/v3/api-docs).

```properties
springdoc.api-docs.path=/docs
```

To use `/docs` for the interactive Swagger UI page, replace that line with the following setting. The JSON will then be served at [http://127.0.0.1:8080/v3/api-docs](http://127.0.0.1:8080/v3/api-docs).

```properties
springdoc.swagger-ui.path=/docs
```

Use distinct paths for the two resources and restart the app after changing a property. [Springdoc configuration properties](https://springdoc.org/properties.html)
