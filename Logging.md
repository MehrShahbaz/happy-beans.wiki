# HappyBeans Logging

## 0) Prerequisites (one-time)
- Spring Boot (Kotlin)
- Logback is the default logging backend for Spring Boot.
- We’ll use KotlinLogging

<details>
<summary>Optional: Gradle dependencies (usually present by default)</summary>

```kotlin
dependencies {
    implementation("io.github.microutils:kotlin-logging-jvm:3.+")
    // Spring Boot starters already bring Logback; no extra dependency typically needed
}
```
</details>

---

## 1) Understand Standard Log Levels
In descending order of severity:
- **FATAL** – Application cannot continue.
- **ERROR** – Serious problems; action required.
- **WARN** – Unexpected or risky situations; not fatal.
- **INFO** – Business events and normal state transitions.
- **DEBUG** – Developer-focused diagnostic details.
- **TRACE** – Ultra‑fine details; typically dev-only.

> **Rule:** Setting a level means all **levels at and above** that severity are logged.

---

## 2) Configure Log Levels in `application.properties`

### 2.1 Base settings
```properties
# application.properties (base)
logging.level.root=INFO
logging.level.happybeans=TRACE

# Show useful information in the console (timestamp, level, thread, correlation ID, logger, message, stacktrace)
logging.pattern.console=%d{yyyy-MM-dd'T'HH:mm:ss.SSSXXX} %-5level [%thread] %X{correlationId:-no-corr} %logger{36} - %msg%n%ex
```

- `logging.level.root=INFO` keeps third‑party libraries from cluttering `DEBUG` but still shows their `INFO` and above.
- `logging.level.happybeans=TRACE` lets **our code** use very verbose logs locally without framework noise.
- `logging.pattern.console` defines the console output, including `%X{correlationId}`.

### 2.2 Recommended profile overrides
To perfectly match our later Logback plan (root at `WARN`), split environment configs:

```properties
# application-dev.properties (developer machines)
logging.level.root=INFO
logging.level.happybeans=TRACE

# application-prod.properties (production)
logging.level.root=WARN
logging.level.happybeans=INFO
```

> Dev = more visibility in your code, Prod = less noise from libraries while still seeing their warnings/errors.

---

## 3) Create an Idiomatic Kotlin Logger (top-level delegate)
The most idiomatic way in Kotlin is a **top-level** logger instance in each file that needs logging:

```kotlin
import mu.KotlinLogging
private val logger = KotlinLogging.logger {}
```

- **Why?** No need to pass loggers around; cheap & thread-safe; message lambdas are only evaluated when enabled.

---

## 4) Log Exceptions with Full Stack Traces (lazy message)
Modify our exception handlers to log both **the exception** _and_ a message, lazily constructed:

```kotlin
catch (ex: Exception) {
    logger.error(ex) { "Unexpected error while processing request." }
}
```

- Using `logger.error(ex) { ... }` ensures the **full stack trace** is captured.
- The lambda `{ ... }` runs only if the level is enabled → **no wasted string building**.
What It Means
Normally, when you write a log statement like logger.error("Something happened: " + variable), the string concatenation ("Something happened: " + variable) is performed first, regardless of whether the log level is enabled. If the log level is set to INFO (the default for production), the resulting string is just discarded. This wastes CPU cycles and memory.

With a lazy message, you pass a lambda function to the logger, which is a block of code to be executed later. The logger checks its current level first. Since you're using logger.error { ... }, it only executes the code inside the {} block if the ERROR level is enabled. If the level is, for example, INFO, the logger simply skips over the entire block without evaluating the string.



---

## 5) Add a Correlation ID Filter (MDC)
A correlation ID is a unique identifier assigned to a single request at the very beginning of its lifecycle. This ID is then included in every log entry generated as that request is processed by your application. This makes it easy to filter logs and see all the actions, from an INFO log showing an order being placed to an ERROR log from a database failure, that are related to a specific transaction.

```kotlin
import org.slf4j.MDC
import org.springframework.stereotype.Component
import org.springframework.web.filter.OncePerRequestFilter
import java.util.UUID
import javax.servlet.FilterChain
import javax.servlet.http.HttpServletRequest
import javax.servlet.http.HttpServletResponse

@Component
class CorrelationIdFilter : OncePerRequestFilter() {

    override fun doFilterInternal(
        request: HttpServletRequest,
        response: HttpServletResponse,
        filterChain: FilterChain
    ) {
        // Check for an incoming correlation ID header. If not present, generate one.
        val correlationId = request.getHeader("X-Correlation-Id") ?: UUID.randomUUID().toString()

        // Store the ID in the Mapped Diagnostic Context (MDC) for Logback to use
        MDC.put("correlationId", correlationId)

        // Return the ID in the response header for client-side tracking
        response.setHeader("X-Correlation-Id", correlationId)

        try {
            // Continue the filter chain
            filterChain.doFilter(request, response)
        } finally {
            // Always clean up the MDC after the request is complete
            MDC.remove("correlationId")
        }
    }
}
```

> **How it fits together:** The `GlobalExceptionHandler` logs _what happened_; the `CorrelationIdFilter` provides the **who/what context** (the request’s ID). Together, they form the complete picture for tracing.

---

## 6) Configure Logback (file separation + rotation)
We’ll define **three appenders** and **two loggers**, then include the correlation ID in patterns.

### 6.1 Create `src/main/resources/logback-spring.xml`

## 7) Use the Logger in Our Code

### 7.1 Business Events with `INFO`
```kotlin
@Service
class CartProductService(
    private val cartProductRepository: CartProductRepository,
    private val dishService: DishService,
) {
    private val logger = mu.KotlinLogging.logger {}

    @Transactional
    fun clear(user: User) {
        logger.info { "Clearing cart for user: ${user.id}" }
        cartProductRepository.deleteAllByUserId(user.id)
        logger.info { "Cart for user: ${user.id} cleared successfully." }
    }
}
```

### 7.2 Detailed Diagnostics with `DEBUG`
```kotlin
logger.debug { "Fetching all available dishes from the database." }
```

### 7.3 Non‑fatal Unexpected Events with `WARN`
```kotlin
logger.warn { "Third-party payment service is taking longer than expected. Using a cached response." }
```

### 7.4 Errors with full stack traces
```kotlin
logger.error(ex) { "Failed to process payment for order ${order.id}" }
```

> With the `CorrelationIdFilter` and `logback-spring.xml` above, **every** log already includes the correlation ID automatically.

---