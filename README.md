# Gradle Web Application

A simple Java Spring Boot web application built with Gradle.

## Technology Stack

- Java 21
- Gradle
- Spring Boot
- Spring Web
- Thymeleaf
- JUnit 5
- GitHub Actions CI

## Run Locally

```bash
gradle bootRun
```

Open the application:

```text
http://localhost:8080
```

Health check:

```text
http://localhost:8080/health
```

## Build

```bash
gradle clean build
```

The application JAR will be created under:

```text
build/libs/
```

## Create GitHub Repository

```bash
git init
git add .
git commit -m "Initial Gradle web application"
git branch -M main
git remote add origin https://github.com/<your-org-or-user>/gradle-webapp.git
git push -u origin main
```
