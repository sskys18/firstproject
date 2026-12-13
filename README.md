# firstproject

A Spring Boot learning project that demonstrates server-rendered pages, database-backed CRUD, and REST APIs. It uses Java 17, Gradle, Spring Data JPA, Mustache templates, and an in-memory H2 database.

## Run locally

Use the Gradle wrapper from the repository root:

```bash
./gradlew bootRun
```

On Windows, run `gradlew.bat bootRun`. The application entry point is `src/main/java/com/example/firstproject/FirstprojectApplication.java`. Open the local app at `http://localhost:8080`.

Example pages include `/hi`, `/bye`, `/random-quote`, `/articles`, and `/members`. H2 is configured in memory, and `src/main/resources/data.sql` supplies example article and coffee rows for the CRUD demonstrations.

To run the project tests:

```bash
./gradlew test
```

## Learning examples

- `controller/` contains Spring MVC examples. `ArticleController` and `MemberController` demonstrate form submission, model data, redirects, and create, list, view, edit, update, and delete flows. `FirstController` and `SecondController` show simple Mustache views and model attributes.
- `api/` contains REST examples: `/api/hello`, CRUD endpoints under `/api/articles` and `/api/coffees`, and `/api/transaction-test` for submitting multiple article forms.
- `dto/`, `entity/`, `repository/`, and `service/` separate form or request data, persisted models, repository access, and business operations.
- `src/main/resources/templates/` contains the Mustache layouts and article and member pages. `src/main/resources/static/` contains a static HTML example.
- `src/main/resources/application.properties` configures the H2 console and database initialization behavior.

Start with the application class, then follow a controller into its DTO, entity, repository or service, and corresponding template or API response.
