# JavaScript (ECMAScript) Notes

**ECMAScript** is the standard (by ECMA International / TC39); **JavaScript** is the implementation. In practice they’re used interchangeably; "ES" refers to spec versions.

## ES6 (2015)

- **Arrow functions** — Shorter syntax, no own `this` (lexical `this`)
- **Classes** — Syntactical sugar over prototype-based inheritance
- **Template literals** — `` `Hello ${name}` `` for interpolation and multi-line strings
- **Destructuring** — `const { a, b } = obj`; `const [x, y] = arr`
- **Promises** — Asynchronous operations with `.then()` / `.catch()`

## ES7 (2016)

- `Array.prototype.includes()` — Check if array contains a value (vs `indexOf !== -1`)
- **Exponentiation** — `**` operator (e.g. `2 ** 3`)

## ES8 (2017)

- **Async/await** — Syntactic sugar over Promises for async flow
- `Object.entries()` / `Object.values()` — Convert object to iterable entries/values

## ES9 (2018)

- **Rest/Spread in objects** — `{ ...obj }`, `{ a, ...rest }`
- **Asynchronous iteration** — `for await...of` for async iterables

## ES10 (2019)

- **Optional catch binding** — `catch { }` without binding variable
- `Array.prototype.flat()` / `flatMap()` — Flatten nested arrays

## ES11 (2020)

- **BigInt** — Arbitrary-precision integers: `9007199254740993n`
- **Dynamic import** — `import()` returns a Promise (code-splitting)
- **Nullish coalescing** — `??` (only `null`/`undefined` trigger fallback)

## ES12 (2021)

- **Logical assignment** — `&&=`, `||=`, `??=` (assign only when LHS is falsy / nullish)

## ES13 (2022)

- **Top-level await** — `await` at module top level (ES modules only)
- **Private class members** — `#field` and `#method()` for true privacy
