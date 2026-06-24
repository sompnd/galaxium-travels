---
name: "java-patterns"
description: "Java coding patterns for Java 17+ including project structure, Spring Boot framework guidance, Lambda handler patterns, testing with JUnit 5 and Mockito, structured JSON logging, secure coding practices, and dependency management. Activate when generating, reviewing, or refactoring Java code."
---

# Java Patterns

> **Skill -- loaded on demand when Kiro determines it is relevant to the task.**
> This skill provides Java coding patterns, project structure conventions, framework guidance (Spring Boot), Lambda handler patterns, testing patterns, logging standards, and secure coding practices.

---

## Language Requirements

- **Minimum version:** Java 17 (LTS). New projects should target Java 17 or 21.
- **Style:** Google Java Style. Use `google-java-format` for automated formatting.
- **Build tools:** Maven or Gradle. Pin dependency versions explicitly.
- **Paradigms:** Both OO and functional. Use streams, lambdas, Optional, and records where they improve readability.

---

## Frameworks

### Quarkus (Preferred for Serverless and Containers)

Use Quarkus for serverless functions, high-throughput services, and ROSA container deployments. Quarkus provides faster startup and lower memory than Spring Boot, with native compilation support.

Key conventions:

- Use CDI injection with `@Inject`. Constructor injection preferred.
- Use JAX-RS annotations (`@Path`, `@GET`, `@POST`) for REST endpoints.
- Use `application.properties` with MicroProfile Config. Profiles use `%dev.`, `%test.`, `%prod.` prefixes.
- For Lambda deployment, use `quarkus-amazon-lambda` extension.
- For ROSA deployment, use `quarkus-openshift` or `quarkus-kubernetes` extensions.
- Use Lombok (`@Data`, `@Builder`, `@RequiredArgsConstructor`) to reduce boilerplate.

### Spring Boot (When Team Has Existing Expertise)

Use Spring Boot when the team has existing Spring expertise or legacy integration needs.

- Use constructor injection, not field injection with `@Autowired`
- Use `@RestController` with `@RequestMapping` at class level
- Return `ResponseEntity<T>` to control status codes explicitly
- Use `@Valid` with Jakarta Bean Validation on request bodies
- Externalize configuration with `application.yml` or `application.properties`
- Use Spring profiles for environment differences. Never put secrets in profile files.
- Use Lombok (`@Data`, `@Builder`, `@RequiredArgsConstructor`) to reduce boilerplate

### Choosing Between Them

| Factor | Quarkus | Spring Boot |
|--------|---------|-------------|
| Startup time | Milliseconds (native) | Seconds |
| Memory footprint | Lower | Higher |
| Lambda cold starts | Minimal (native) | Noticeable |
| ROSA deployment | Native OpenShift integration | Standard containerization |
| Ecosystem | MicroProfile + Jakarta EE | Largest Java ecosystem |
| Native compilation | Built-in (GraalVM) | Requires Spring Native |

---

## Project Structure (Maven)

```
my-service/
  pom.xml
  src/
    main/
      java/com/example/myservice/
        Application.java              # Spring Boot main class
        api/                           # REST controllers
        domain/                        # JPA entities, enums
        repository/                    # Spring Data repositories
        service/                       # Business logic (@Transactional)
        client/                        # External service clients
        scheduler/                     # Scheduled tasks
      resources/
        application.properties
    test/
      java/com/example/myservice/
        api/                           # Controller tests
        service/                       # Service tests
```

### Naming Conventions

- Package: `com.<org>.<service>` (lowercase)
- Classes: `PascalCase`
- Methods/fields: `camelCase`
- Constants: `UPPER_SNAKE_CASE`

---

## Lambda Handler Patterns

### Standard Handler

```java
import com.amazonaws.services.lambda.runtime.Context;
import com.amazonaws.services.lambda.runtime.RequestHandler;
import com.amazonaws.services.lambda.runtime.events.APIGatewayProxyRequestEvent;
import com.amazonaws.services.lambda.runtime.events.APIGatewayProxyResponseEvent;

public class Handler implements RequestHandler<APIGatewayProxyRequestEvent, APIGatewayProxyResponseEvent> {

    @Override
    public APIGatewayProxyResponseEvent handleRequest(APIGatewayProxyRequestEvent event, Context context) {
        try {
            // Business logic
            return new APIGatewayProxyResponseEvent()
                .withStatusCode(200)
                .withBody("{\"status\": \"ok\"}");
        } catch (Exception e) {
            context.getLogger().log("Error: " + e.getMessage());
            return new APIGatewayProxyResponseEvent()
                .withStatusCode(500)
                .withBody("{\"error\": \"Internal server error\"}");
        }
    }
}
```

### Quarkus Lambda (JVM mode)

```java
@Named("handler")
public class Handler implements RequestHandler<APIGatewayProxyRequestEvent, APIGatewayProxyResponseEvent> {

    @Inject OrderService orderService;

    @Override
    public APIGatewayProxyResponseEvent handleRequest(APIGatewayProxyRequestEvent event, Context context) {
        // Quarkus DI is available
        return new APIGatewayProxyResponseEvent()
            .withStatusCode(200)
            .withBody(orderService.process(event));
    }
}
```

Handler string for CDK: `io.quarkus.amazon.lambda.runtime.QuarkusStreamHandler::handleRequest`

### Quarkus Lambda (Native mode)

Same handler code as JVM. Uses `Runtime.PROVIDED_AL2023` and handler `bootstrap` in CDK.

---

## Logging

Use SLF4J with Lombok `@Slf4j`. Output structured JSON for production.

```java
@Slf4j
@Service
@RequiredArgsConstructor
public class BookingService {

    public Booking createBooking(BookingRequest request) {
        log.info("Creating booking for user {}", request.getUserId());
        try {
            // business logic
            log.info("Booking created successfully: {}", booking.getId());
            return booking;
        } catch (Exception e) {
            log.error("Booking creation failed for user {}", request.getUserId(), e);
            throw e;
        }
    }
}
```

For Lambda, use AWS Lambda Powertools for Java with `@Logging(logEvent = true)`.

---

## Testing (JUnit 5 + Mockito)

```java
@ExtendWith(MockitoExtension.class)
class BookingServiceTest {

    @Mock private BookingRepository repository;
    @InjectMocks private BookingService service;

    @Test
    @DisplayName("Should create booking with valid input")
    void shouldCreateBookingWithValidInput() {
        when(repository.save(any())).thenReturn(new Booking("booking-1"));

        Booking result = service.createBooking(new BookingRequest("user-1", "flight-1"));

        assertThat(result.getId()).isEqualTo("booking-1");
        verify(repository).save(any());
    }

    @Test
    @DisplayName("Should throw when flight not found")
    void shouldThrowWhenFlightNotFound() {
        when(repository.findFlight("invalid")).thenReturn(Optional.empty());

        assertThatThrownBy(() -> service.createBooking(new BookingRequest("user-1", "invalid")))
            .isInstanceOf(FlightNotFoundException.class);
    }

    @ParameterizedTest
    @CsvSource({"0", "-1", "-100"})
    @DisplayName("Should reject invalid quantities")
    void shouldRejectInvalidQuantities(int quantity) {
        assertThrows(IllegalArgumentException.class,
            () -> service.createBooking(new BookingRequest("user-1", "flight-1", quantity)));
    }
}
```

---

## Secure Coding

- Use Jakarta Bean Validation (`@NotNull`, `@Size`, `@Pattern`) at controller boundaries
- Use parameterized queries (JPA named params or Spring Data derived queries)
- Never hardcode secrets. Use AWS Secrets Manager or environment variables.
- Catch specific exceptions. Never bare `catch (Exception e)` without re-throwing.
- Use `java.time` APIs, never `java.util.Date`
- Return `Optional` instead of `null` for methods that may not have a result

---

## Common Anti-Patterns to Flag

- Field injection with `@Autowired` instead of constructor injection
- `System.out.println` or `e.printStackTrace()` instead of structured logging
- Catching `Exception` or `Throwable` without specific handling
- Mutable shared state without synchronization
- String concatenation in SQL queries
- Version ranges or `LATEST` in dependency declarations
- Missing `@Transactional` on service methods that modify data
- Manual getters/setters where Lombok would suffice
- Returning `null` where `Optional` would be clearer
- Empty catch blocks
