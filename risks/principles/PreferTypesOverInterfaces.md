# Prefer Types Over Interfaces

## Preferences

- Points: 10
- Quality Criteria:
  - Readability
  - AgentIntelligibility

## Purpose

Types are lightweight and flexible, they also allow for strictness that interfaces in TypeScript are not. Interfaces have their uses. Obvious one to describe behavior, secondary one to have open interfaces that can be extended in various places.

That does however reduce strictness of code, and interfaces should be used where those features are necessary.

## Reason: Interfaces Without Behaviour

A `type` describes data type, while `interface` describes data with behaviour. Prefer `type` over `interface` where possible.

Every interface declaration is checked, exported or not. An interface has behaviour when at least one of its members is a function: a method signature, a call signature, a construct signature, or a property or index signature whose type is a function type. An interface that extends another interface is using the open, extendable nature of interfaces and is allowed as it is.

An interface without behaviour that extends nothing must be declared as a type.

### Example

Consider bad code:

```
interface Step {
  keyword: string
  text: string
}
```

Replace with a type:

```
type Step = {
  keyword: string
  text: string
}
```

An interface is right when it has behaviour or extends another interface:

```
interface Scanner {
  scan(files: string[]): ScannedRow[]
}

interface AdminUser extends User {
  level: number
}
```

### Constraints

- $.declarationsInterfaces[?(!@.hasMethods && !@.extendsInterface)]
