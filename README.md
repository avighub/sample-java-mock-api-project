# API Test Framework

Minimal Maven test automation framework using Java, Rest Assured, JUnit 5, and Hamcrest.

## Requirements

- Java 17+
- Maven 3.9+

## Structure

```
pom.xml
src/test/java/com/example/api/
  BaseApiTest.java           # Shared request/response specs + base URI config
  JsonPlaceholderApiTest.java # Sample tests against https://jsonplaceholder.typicode.com
```

## Run tests

```bash
mvn test
```

Override the target API without editing code:

```bash
mvn test -Dbase.uri=https://jsonplaceholder.typicode.com
```

Change the bytecode/API target without editing the POM:

```bash
mvn test -Dmaven.compiler.release=21
```

## Dependencies

- `io.rest-assured:rest-assured` 5.5.0
- `org.junit.jupiter:junit-jupiter` 5.11.4
- `org.hamcrest:hamcrest` 2.2
- `maven-surefire-plugin` 3.5.2
