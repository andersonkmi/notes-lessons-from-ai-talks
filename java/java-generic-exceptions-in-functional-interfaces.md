# Generic Exceptions in Functional Interfaces: `VoidCallable<E extends Exception>`

Related: [Functional Interfaces and Retry](java-functional-interfaces-and-retry.md)

## Is `VoidCallable` part of Java?

No. It is **not** in the language or the JDK. It is a common user-defined interface name
(e.g. Apache Hadoop `LambdaTestUtils.VoidCallable`, Hypersistence Utils
`io.hypersistence.utils.test.transaction.VoidCallable`, many test helpers).
Cmd+click it in IntelliJ to find where yours comes from.

## Why people define it

| JDK type | Returns a value? | Checked exceptions? |
|---|---|---|
| `Runnable` | no | **no** |
| `Callable<V>` | **yes, mandatory** | yes (`throws Exception`) |

Goal: **no return value + checked exceptions allowed**, without `return null;` in every lambda.

```java
@FunctionalInterface
public interface VoidCallable<E extends Exception> {
    void call() throws E;
}
```

## Type parameter in the `throws` clause

Standard Java since Java 5. The exception type becomes generic, just like a value type:

```java
public <E extends Exception> void runWithRetry(VoidCallable<E> action) throws E {
    action.call();
}

runWithRetry(() -> Files.delete(path));   // E inferred as IOException -> caller must handle it
runWithRetry(() -> System.out.println()); // E inferred as RuntimeException -> nothing to catch
```

**JLS §18.4 rule:** an inference variable that appears only in a `throws` clause and is otherwise
unconstrained resolves to `RuntimeException`. So callers only handle what their lambda actually throws,
unlike a blanket `throws Exception`.

## The wildcard: `VoidCallable<? extends Exception>`

"A `VoidCallable` whose exception type is *some* subtype of `Exception` — I don't care which."
Useful for heterogeneous collections, fields, parameters:

```java
List<VoidCallable<? extends Exception>> cleanupTasks = new ArrayList<>();
cleanupTasks.add(() -> Files.delete(tmp));     // IOException variant
cleanupTasks.add(() -> connection.close());    // SQLException variant

for (VoidCallable<? extends Exception> task : cleanupTasks) {
    try {
        task.call();               // compiler only knows "throws some Exception"
    } catch (Exception exception) {
        log.warn("cleanup failed", exception);
    }
}
```

**Trade-off:** with the wildcard you lose precise exception checking and must catch `Exception`.

## Library equivalents

- **Apache Commons Lang 3:** `FailableRunnable<E extends Throwable>` and the whole `Failable*` family.
- **JUnit 5:** `Executable` (`void execute() throws Throwable`), used by `assertThrows`.
- **AssertJ:** `ThrowingCallable`.
- **Spring 6+:** `org.springframework.util.function.ThrowingSupplier` / `ThrowingConsumer`.

## Investigate further

- Bounded wildcards and **PECS** ("Producer Extends, Consumer Super") — *Effective Java*, Item 31.
- **Sneaky throws** — abusing generic `throws` to throw undeclared checked exceptions (Lombok `@SneakyThrows`).
- JLS §18.4 — the inference rule above.
