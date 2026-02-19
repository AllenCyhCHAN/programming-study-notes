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
