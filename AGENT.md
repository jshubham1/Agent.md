# AGENTS.md - Java Spring Boot Multi-Module Project

## Project Overview

This is a **Java 21** multi-module Spring Boot application built with **Maven** and **Spring Boot 3.5**. The project is organized into multiple modules for better separation of concerns, maintainability, and scalability. Each module has a specific responsibility in the overall application architecture.

## Technology Stack

- **Java**: 21 (LTS)
- **Spring Boot**: 3.5.x
- **Build Tool**: Maven
- **IDE**: IntelliJ IDEA
- **Architecture**: Multi-module project structure

## Multi-Module Project Structure

The project follows a clean layered architecture with the following modules:

```
root-project/
├── pom.xml                    # Parent POM
├── common/                    # Shared utilities and constants
│   ├── src/main/java/
│   └── pom.xml
├── domain/                    # Domain entities and models
│   ├── src/main/java/
│   └── pom.xml
├── repository/                # Data access layer (JPA repositories)
│   ├── src/main/java/
│   └── pom.xml
├── service/                   # Business logic and services
│   ├── src/main/java/
│   └── pom.xml
├── web/                       # REST controllers and main application
│   ├── src/main/java/
│   └── pom.xml
└── README.md
```

### Module Dependencies

- `web` → depends on `service`, `domain`, `common`
- `service` → depends on `repository`, `domain`, `common`
- `repository` → depends on `domain`, `common`
- `domain` → depends on `common`
- `common` → no dependencies (base module)

## Build and Development Commands

### Maven Commands
```bash
# Clean and compile the entire project
mvn clean compile

# Run tests for all modules
mvn clean test

# Package the application
mvn clean package

# Run the Spring Boot application (from web module)
mvn spring-boot:run -pl web

# Install all modules to local repository
mvn clean install

# Run specific module tests
mvn test -pl <module-name>

# Skip tests during build
mvn clean package -DskipTests
```

### IntelliJ IDEA Setup
- Import as Maven project
- Ensure Project SDK is set to Java 21
- Enable annotation processing
- Configure Maven home directory
- Set language level to 21

## Java 21 Specific Instructions

### CRITICAL: Always use Java 21 features and syntax
- **Virtual Threads**: Leverage virtual threads for I/O-bound operations
- **Pattern Matching**: Use pattern matching for instanceof and switch expressions
- **Records**: Prefer records for immutable data classes
- **Text Blocks**: Use text blocks for multi-line strings
- **Sealed Classes**: Use sealed classes for controlled inheritance

### Virtual Threads Configuration
```java
// Enable virtual threads in Spring Boot
@Configuration
public class VirtualThreadConfig {
    
    @Bean
    public TaskExecutor taskExecutor() {
        return new VirtualThreadTaskExecutor("vt-");
    }
}
```

### Spring Boot 3.5 Configuration
```properties
# application.properties
spring.threads.virtual.enabled=true
server.tomcat.threads.max=200
```

## Code Quality and Best Practices

### Production-Grade Code Standards

1. **Clean Code Principles**
   - Use meaningful variable and method names
   - Keep methods small and focused (max 20 lines)
   - Follow Single Responsibility Principle
   - Use proper exception handling with custom exceptions

2. **Spring Boot Best Practices**
   - Use `@Component`, `@Service`, `@Repository` annotations appropriately
   - Implement proper dependency injection with constructor injection
   - Use `@ConfigurationProperties` for configuration binding
   - Implement proper logging with SLF4J
   - Use Spring profiles for different environments

3. **Java 21 Coding Standards**
   - Use `var` keyword judiciously for local variables
   - Implement proper null safety with Optional
   - Use Stream API for collection processing
   - Leverage new Collections methods and features
   - Use switch expressions instead of switch statements

4. **Architecture Guidelines**
   - Keep controllers thin - only handle HTTP concerns
   - Put business logic in service layer
   - Use DTOs for API contracts
   - Implement proper validation with Bean Validation
   - Use mapper classes for entity-DTO conversion

### Code Formatting and Style
- Follow Google Java Style Guide
- Use 4 spaces for indentation
- Line length: 120 characters maximum
- Always use curly braces for control structures
- Order imports: static imports first, then regular imports

### Error Handling
```java
// Use proper exception hierarchy
@ResponseStatus(HttpStatus.NOT_FOUND)
public class EntityNotFoundException extends RuntimeException {
    public EntityNotFoundException(String message) {
        super(message);
    }
}

// Global exception handler
@ControllerAdvice
public class GlobalExceptionHandler {
    // Handle exceptions properly with appropriate HTTP status codes
}
```

## Testing Instructions

### Testing Strategy
- **Unit Tests**: Test individual components in isolation
- **Integration Tests**: Test module interactions
- **Web Layer Tests**: Use `@WebMvcTest` for controller testing
- **Repository Tests**: Use `@DataJpaTest` for repository testing
- **Service Tests**: Use `@ExtendWith(MockitoExtension.class)` for service testing

### Testing Commands
```bash
# Run all tests
mvn test

# Run tests with coverage
mvn test jacoco:report

# Run integration tests
mvn verify

# Run specific test class
mvn test -Dtest=YourTestClass

# Run tests in specific module
mvn test -pl web
```

### Test Configuration
```java
@SpringBootTest
@TestPropertySource(properties = {
    "spring.datasource.url=jdbc:h2:mem:testdb",
    "spring.jpa.hibernate.ddl-auto=create-drop"
})
class IntegrationTest {
    // Test implementation
}
```

## Dependency Management

### Parent POM Configuration
```xml
<properties>
    <java.version>21</java.version>
    <maven.compiler.source>21</maven.compiler.source>
    <maven.compiler.target>21</maven.compiler.target>
    <spring-boot.version>3.5.x</spring-boot.version>
</properties>
```

### Essential Dependencies
- Spring Boot Starter Web
- Spring Boot Starter Data JPA
- Spring Boot Starter Validation
- Spring Boot Starter Test
- Spring Boot Starter Security (if security is needed)
- Database drivers (H2 for testing, PostgreSQL/MySQL for production)

## Security Considerations

1. **Input Validation**
   - Validate all input parameters using Bean Validation
   - Sanitize data before processing
   - Use parameterized queries to prevent SQL injection

2. **Authentication & Authorization**
   - Implement Spring Security if needed
   - Use JWT tokens for stateless authentication
   - Implement proper role-based access control

3. **Configuration Security**
   - Never hardcode sensitive information
   - Use Spring profiles for environment-specific configs
   - Store secrets in environment variables or configuration servers

## Performance Guidelines

1. **Database Optimization**
   - Use lazy loading appropriately
   - Implement proper indexing
   - Use pagination for large datasets
   - Configure connection pooling

2. **Caching Strategy**
   - Use Spring Cache abstraction
   - Implement appropriate cache eviction policies
   - Use Redis or Caffeine for distributed caching

3. **Virtual Threads Usage**
   - Use virtual threads for I/O-bound operations
   - Avoid CPU-intensive tasks in virtual threads
   - Configure appropriate thread pools

## Development Workflow

1. **Before Making Changes**
   - Create feature branch from main
   - Ensure all existing tests pass
   - Review module dependencies

2. **During Development**
   - Write tests first (TDD approach)
   - Follow clean code principles
   - Add proper logging and error handling
   - Update documentation if needed

3. **Before Committing**
   - Run `mvn clean test` to ensure all tests pass
   - Run `mvn clean package` to ensure build succeeds
   - Check code formatting and style
   - Verify no compilation warnings

## Module-Specific Guidelines

### Common Module
- Contains shared utilities, constants, and configurations
- Should have no external dependencies except essential ones
- Provide base exceptions and common DTOs

### Domain Module
- Contains JPA entities and domain models
- Use proper JPA annotations and relationships
- Implement equals, hashCode, and toString methods
- Use Bean Validation annotations

### Repository Module
- Extends Spring Data JPA repositories
- Create custom query methods when needed
- Use `@Query` annotation for complex queries
- Implement proper transaction management

### Service Module
- Contains business logic and orchestration
- Use `@Transactional` annotation appropriately
- Implement proper error handling and logging
- Keep methods focused and testable

### Web Module
- Contains REST controllers and main application class
- Use proper HTTP status codes
- Implement request/response DTOs
- Add proper API documentation with OpenAPI/Swagger

## Important Reminders for Copilot

- **ALWAYS** use Java 21 syntax and features
- **ALWAYS** maintain the multi-module structure - don't merge modules
- **ALWAYS** follow Spring Boot 3.5 conventions and best practices
- **ALWAYS** write production-grade, clean, and maintainable code
- **ALWAYS** add proper error handling and logging
- **ALWAYS** write corresponding tests for new functionality
- **ALWAYS** use constructor injection over field injection
- **ALWAYS** validate input parameters
- **ALWAYS** follow the existing code style and formatting
- **NEVER** break module dependencies or introduce circular dependencies
- **NEVER** hardcode configuration values
- **NEVER** skip exception handling
- **NEVER** commit code without tests
