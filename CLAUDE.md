# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

Run all Maven commands from the `freemarker-webapp/` directory.

```bash
# Compile the project
mvn compile

# Run tests
mvn test

# Run a single test class
mvn test -Dtest=HelloControllerTest

# Run a single test method
mvn test -Dtest=HelloControllerTest#helloWithDefaultName

# Package as WAR file
mvn package

# Clean and rebuild
mvn clean package
```

## Deployment

The application packages as `target/hello.war` for deployment to Tomcat 11. Copy the WAR file to Tomcat's `webapps/` directory.

## Architecture

This is a Spring Framework 7 MVC web application using programmatic configuration (no XML).

**Configuration Layer** (`com.example.hello.config`):
- `WebAppInitializer` - Servlet 6.1 initializer that bootstraps the DispatcherServlet (replaces web.xml)
- `WebConfig` - Spring MVC configuration with Freemarker view resolver

**Web Layer** (`com.example.hello.controller`):
- Controllers handle HTTP requests and return view names
- Freemarker templates in `src/main/webapp/WEB-INF/views/` render HTML

**Key Dependencies**:
- Spring Framework 7.0 (Jakarta EE 11 baseline)
- Freemarker 2.3.33 for templating
- Jakarta Servlet API 6.1 (provided by Tomcat 11)
- JUnit 6 for testing (required by Spring 7)
- Java 17+ required
