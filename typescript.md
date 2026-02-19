# TypeScript Notes

## Overview

- Strongly typed programming language that builds on JavaScript
- Compiles down to JavaScript
- **Static typing** → type checking at compile time (catch mistakes as you code)
- **JavaScript** → dynamically typed → type checking at runtime

## Advantages

- Less error prone
- More maintainable and scalable
- More readable — type annotations act as documentation
- IDE support: autocomplete, hints, inline errors

## Strict Options (`tsconfig.json`)

- `noImplicitAny` — error on implicitly `any` typed expressions
- `strictNullChecks` — `null`/`undefined` must be handled explicitly
- `strictFunctionTypes` — stricter function type checking

## Interface vs Type

| Use case | Interface | Type |
|----------|-----------|------|
| Objects with inheritance / future extension | ✓ | |
| Primitives, unions, complex structures without extension | | ✓ |

- **Interface** — allows extension via `extends`
- **Type** — supports composition (`&`, `\|`)

## Safety & Reusability

- `readonly` — prevent mutation of properties
- **Utility types**: `Partial<T>`, `Pick<T, K>`, `Omit<T, K>`, `Readonly<T>`

## Null / Undefined Handling

- **Optional chaining** `?.` — short-circuit when value is `null`/`undefined`
- **Nullish coalescing** `??` — fallback only when `null` or `undefined` (unlike `||` which skips falsy values like `0` or `""`)

## Type Guards

An expression that narrows a union type via runtime checks. Built-in: `typeof`, `instanceof`, `in`. User-defined: `x is Fish` (type predicate) — e.g. `function isFish(pet: Fish | Bird): pet is Fish { return (pet as Fish).swim !== undefined; }`.

[Ref: Advanced Types — TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/advanced-types.html)

## Exhaustive Checking

Use `never` in switch/if-else to ensure all cases are handled:

```ts
function assertNever(x: never): never {
  throw new Error("Unexpected: " + x);
}

type Shape = { kind: "circle"; r: number } | { kind: "rect"; w: number; h: number };

function area(s: Shape): number {
  switch (s.kind) {
    case "circle": return Math.PI * s.r ** 2;
    case "rect": return s.w * s.h;
    default: return assertNever(s); // compile error if a case is missed
  }
}
```

## Version Highlights

| Version | Notable features |
|---------|------------------|
| 2.0 | `--strictNullChecks`, improved control flow analysis |
| 2.1 | `readonly` modifier, mapped types |
| 2.8 | Conditional types, `infer` |
| 3.0 | Project references, `unknown` type |
| 4.0 | Variadic tuples, template literal types |
| 4.1 | `import type` / `export type` |
| 4.5+ | `const` type parameters, `satisfies` operator |
| 5.0 | Decorators (stage 3), `const` in generics |

Note: `satisfies` (TS 4.9) — validate type without widening: `const config = { ... } satisfies Config`
