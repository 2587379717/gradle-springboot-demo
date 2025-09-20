# Gradle Spring Boot Demo

This repository demonstrates how to build and run a **Spring Boot** application using the **Gradle** build system.

---

## Features

- Gradle build system support
- Minimal setup for local development

---

## Requirements

- **Java 21+**
  > The project uses JDK 21 by default.
  > You can change the version in libs.versions.toml.

- **Gradle 9+**
  > The project uses Gradle 9 by default.
  > You can change the version in gradle/wrapper/gradle-wrapper.properties.

---

## How to Run

```bash
# Build the project
./gradlew clean build

# Run with active profile (example: dev)
java -jar demo/build/libs/demo-0.0.1-M1.jar --spring.profiles.active=dev
```

---

## License

This project is licensed under the [MIT License](https://opensource.org/licenses/MIT).
