# Java Notes

## JUnit 5 Parameterized Tests

Run the same test method multiple times with different arguments. Use `@ParameterizedTest` instead of `@Test` and supply at least one **argument source**.

### Argument sources

| Source | Use case |
|--------|----------|
| `@ValueSource` | Primitives, strings |
| `@CsvSource` | Comma-separated values inline |
| `@CsvFileSource` | Load rows from a CSV file |
| `@MethodSource` | Values from a static method |
| `@ArgumentsSource` | Custom `ArgumentsProvider` |
| `@EnumSource` | Enum constants |

### Example

```java
@ParameterizedTest
@ValueSource(strings = { "racecar", "radar", "able was I saw elba" })
void palindromes(String candidate) {
    assertTrue(StringUtils.isPalindrome(candidate));
}
```

### Dependency

Requires `junit-jupiter-params` in addition to core JUnit 5.

**Ref:** [Guide to JUnit 5 Parameterized Tests | Baeldung](https://www.baeldung.com/parameterized-tests-junit-5)

## Garbage Collection (GC)

JVM reclaims heap memory for objects with no references. **Young generation** (Eden + Survivor) for short-lived objects; **Old generation** (Tenured) for long-lived. Common collectors: Serial, Parallel (throughput), CMS (low pause, deprecated), **G1** (default in many JDKs), ZGC / Shenandoah (low-latency). Tuning: heap size (`-Xmx`/`-Xms`), GC choice (`-XX:+UseG1GC`), logs (`-Xlog:gc*`).

## Buffering in I/O

**BufferedInputStream / BufferedOutputStream** (and **BufferedReader / BufferedWriter** for text) wrap a raw stream and use an in-memory buffer. Reads/writes go through the buffer instead of the OS one-by-one, reducing system calls and improving throughput. Flush when you need data written immediately (e.g. before closing or after critical writes). Use when doing sequential read/write of larger data.
