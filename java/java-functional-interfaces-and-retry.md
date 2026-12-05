# Functional Interfaces and Retry: Passing Behavior as a Parameter

Related: [Generic Exceptions in Functional Interfaces](java-generic-exceptions-in-functional-interfaces.md)

## 1. Functional interfaces

A functional interface has **exactly one abstract method** (SAM, "single abstract method").
That is what allows lambdas and method references to be used where the interface is expected.

```java
@FunctionalInterface          // optional; makes the compiler enforce the SAM rule
public interface Greeter {
    String greet(String name);

    default Greeter loud() {  // default/static methods don't count
        return name -> greet(name).toUpperCase();
    }
}

Greeter greeter = name -> "Hello, " + name;   // lambda
Greeter viaRef = String::valueOf;             // method reference
```

### Standard interfaces (`java.util.function`)

| Interface | Signature | Typical use |
|---|---|---|
| `Supplier<T>` | `T get()` | lazy values, factories |
| `Consumer<T>` | `void accept(T)` | side effects |
| `Function<T,R>` | `R apply(T)` | transformations |
| `Predicate<T>` | `boolean test(T)` | filters |
| `UnaryOperator<T>` / `BinaryOperator<T>` | `T apply(T)` / `T apply(T,T)` | same-type operations |
| `Runnable` (`java.lang`) | `void run()` | "just do it" |

**Catch:** none of them declare checked exceptions. A `Supplier<T>` cannot wrap a call that
throws `IOException`. That is why libraries define their own, e.g. `ThrowingSupplier` or
Spring's `org.springframework.core.retry.Retryable`.

## 2. A hand-rolled retry helper

```java
@FunctionalInterface
public interface ThrowingSupplier<T> {
    T get() throws Exception;
}

public class Retrier {

    public <T> T retry(ThrowingSupplier<T> action, int maxAttempts, Duration baseDelay) throws Exception {
        Exception lastFailure = null;
        for (int attempt = 1; attempt <= maxAttempts; attempt++) {
            try {
                return action.get();
            } catch (Exception exception) {
                lastFailure = exception;
                if (attempt < maxAttempts) {
                    pause(baseDelay.multipliedBy(attempt));   // linear backoff
                }
            }
        }
        throw lastFailure;
    }

    private void pause(Duration delay) throws InterruptedException {
        Thread.sleep(delay);   // Java 19+
    }
}

String body = retrier.retry(() -> httpClient.fetch(url), 3, Duration.ofMillis(200));
```

**Key insight:** the retry logic doesn't care *what* it retries. The functional interface
separates the "what" (the lambda) from the "how often / how long to wait" (the retrier).

## 3. `@Retryable` in Spring

### Spring Retry (`spring-retry` library)

```java
@Configuration
@EnableRetry
class RetryConfig {}

@Service
class PaymentClient {

    @Retryable(retryFor = IOException.class, maxAttempts = 3,
               backoff = @Backoff(delay = 500, multiplier = 2))
    public Receipt charge(Order order) throws IOException {
        return gateway.charge(order);
    }

    @Recover   // invoked after all attempts fail; same return type, exception first param
    public Receipt fallback(IOException exception, Order order) {
        return Receipt.pending(order);
    }
}
```

### Spring Framework 7 (built-in resilience)

- `@Retryable` in `org.springframework.resilience.annotation`, enabled via `@EnableResilientMethods`.
- Programmatic `RetryTemplate` in `org.springframework.core.retry`.
- `org.springframework.core.retry.Retryable<R>` is itself a functional interface
  (roughly `R execute() throws Throwable`), so:

```java
String result = retryTemplate.execute(() -> client.fetch());
```

Check the javadoc of your exact version for attribute names (e.g. `maxAttempts` vs `maxRetries`).

### Gotchas

1. **Proxy-based:** self-invocation (`this.charge(...)`) bypasses the proxy and is **not retried**.
2. **Idempotency:** only retry operations that are safe to repeat.
3. **Exception selection:** retry transient failures (timeouts, 503), not permanent ones (400, validation).
4. **Backoff with jitter:** avoid synchronized retry storms ("thundering herd").

## Investigate further

- `Function.andThen` / `compose`, `Predicate.and` / `negate` — function composition.
- Why Spring's `Retryable` declares `throws Throwable` instead of using `Supplier`.
- Resilience4j `Retry.decorateSupplier(...)` — decorator pattern purely with functional interfaces.
- How Spring AOP proxies work (explains gotcha #1).

## Resources

- *Effective Java* (3rd ed.), Joshua Bloch — Items 42–44.
- *Modern Java in Action*, Urma, Fusco & Mycroft — lambdas and functional-style chapters.
- "Timeouts, retries, and backoff with jitter", Marc Brooker — AWS Builders' Library.
- *Release It!* (2nd ed.), Michael Nygard — stability patterns.
