# Clearly Named Errors

## Preferences

- Points: 10
- Quality Criteria:
  - Readability
  - AgentIntelligibility

## Purpose

A reader should know a type is an error from its name, without opening it. `Timeout` hides that it extends `Error`; `TimeoutError` does not. One vocabulary for errors also keeps error handling searchable: everything that can be thrown or returned as a failure is found by its suffix.

## Reason: Error Declarations

An error is named as one. A class or interface that is an error ends with `Error` or `Failure`.

An error declaration is a class or interface whose inheritance chain reaches `Error`, or any declaration already named with an `Error` or `Failure` suffix. Its name must end with `Error` or `Failure`. Exported or not, it is checked.

### Example

Consider bad code:

```
export class Timeout extends Error {}
```

Replace with a name that says what it is:

```
export class TimeoutError extends Error {}
```

### Constraints

- $.declarationsErrors[?(!@.hasErrorOrFailureSuffix)]

## Reason: Error Aliases

A type alias built only from errors is an error too, and ends with `Error` or `Failure`.

An error alias is a type alias whose members, the parts of its union or intersection or the single type it refers to, are all errors. A member is an error when its name ends with `Error` or `Failure`, or when it is itself a type alias in the scanned code that is built only from errors. A type alias that mixes errors with other types, such as `type SaveResult = User | NotFoundError`, is a result, not an error, and is not checked.

### Example

Consider bad code:

```
export type BusinessProblem = SyrenkaApiError | SyrenkaReferenceError
```

Replace with a name that says what it is:

```
export type BusinessFailure = SyrenkaApiError | SyrenkaReferenceError
```

### Constraints

- $.errorAliases[?(@.allMembersAreErrors && !@.hasErrorOrFailureSuffix)]
