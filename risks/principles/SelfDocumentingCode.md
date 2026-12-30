# Self Documenting Code

## Preferences

- Points: 10
- Quality Criteria:
  - Readability
  - AgentIntelligibility

## Purpose

Code explains itself through its names. A reader, human or AI, should find what a thing is and why it is there in the thing itself, not in a note beside it and not by looking elsewhere.

## Reason: Single-Line Comments

A `//` comment is a sign that the code next to it could not say what it meant. It goes stale the moment the code changes, and a reader, human or AI, cannot tell a current comment from an outdated one. JSDoc is different: it is structured documentation of a public contract, read by tools as well as people.

Every `//` comment is reported. JSDoc blocks (`/** … */`) are not.

### Example

Consider bad code:

```
// the line the node starts on
const line = lineOf(node)
```

Move the information into the name and delete the comment:

```
const nodeStartLine = lineOf(node)
```

### Constraints

- $.comments[?(@.kind == 'SingleLine')]

## Reason: One-Word Names

A single-word name such as `line`, `Client` or `Step` names a category, not the thing: which line, a client of what, a step in which process. The reader has to look elsewhere to find out, and an AI that cannot hover has nowhere to look.

A written type next to the name answers the question: `files: string[]` says these are file names, not `File` objects or buffers. So a one-word constant, variable or parameter is acceptable when its type is written beside it, and reported when the reader would have to infer it. Classes, interfaces, type aliases and enums have no type to write beside them and are always checked.

A name is one word when it has no second part: no camelCase hump, no underscore, no digit.

### Example

Consider bad code:

```
const files = readdirSync(dir)
const visit = (node: ts.Node): void => {}
modifiers.some((modifier) => modifier.kind === ts.SyntaxKind.AsyncKeyword)

class Client {}

type Step = { name: string }
```

Write the type beside the name, or give the name a second word:

```
const files: string[] = readdirSync(dir)
const visitNode = (node: ts.Node): void => {}
modifiers.some((modifier: ts.Modifier) => modifier.kind === ts.SyntaxKind.AsyncKeyword)

class RegistryClient {}

type BddStep = { name: string }
```

### Constraints

- $.declarationsNamed[?(@.name.match(/^([A-Z]?[a-z]+|[A-Z]+)$/) && @.isTypeAnnotated !== true)]
- $.declarationsVariables[?(@.name.match(/^([A-Z]?[a-z]+|[A-Z]+)$/) && @.isTypeAnnotated !== true)]
- $.functionParameters[?(@.name.match(/^([A-Z]?[a-z]+|[A-Z]+)$/) && @.isTypeAnnotated !== true)]
