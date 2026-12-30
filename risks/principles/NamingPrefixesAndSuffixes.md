# Naming Prefixes And Suffixes

## Preferences

- Points: 10
- Quality Criteria:
  - Readability
  - AgentIntelligibility

## Purpose

A prefix or a suffix is a promise about what a name holds. `isEnabled` holds a yes or no, `lineCount` holds a quantity, `pageOf` reads one thing from another. When every name keeps its promise, a reader, human or AI, knows the shape of a value from its name alone, and an expression built from such names reads as a sentence: `if (isNamedClass && hasErrorMembers)`, `cursorIndex + deltaRows`.

## Reason: Booleans

A boolean is named as a question with a yes or no answer. Its name starts with `is`, `has`, `should`, `did`, `can`, `will` or `does`.

`enabled`, `strict` or `found` leave the reader guessing whether the name holds a flag, a value or a thing. `isEnabled`, `isStrict` and `wasFound` read as the condition they are.

Every constant, variable and parameter whose type is `boolean` is checked, and every function or method whose type returns `boolean`. The name must start with one of the prefixes followed by a capital letter, so `isolated` does not pass as `is`.

### Example

Consider bad code:

```
const named = parent.name !== undefined
let found = false
const matching = (name: string): boolean => PATTERN.test(name)
function scan(strict: boolean): void {}
```

Replace with names that ask the question:

```
const isNamed = parent.name !== undefined
let wasFound = false
const isMatching = (name: string): boolean => PATTERN.test(name)
function scan(isStrict: boolean): void {}
```

### Constraints

- $.declarationsNamed[?(@.type == 'boolean' && !@.name.match(/^(is|has|should|did|can|will|does)[A-Z]/))]
- $.declarationsNamed[?(@.type && @.type.match(/=> boolean$/) && !@.name.match(/^(is|has|should|did|can|will|does)[A-Z]/))]
- $.declarationsVariables[?(@.type == 'boolean' && !@.name.match(/^(is|has|should|did|can|will|does)[A-Z]/))]
- $.functionParameters[?(@.type == 'boolean' && !@.name.match(/^(is|has|should|did|can|will|does)[A-Z]/))]

## Reason: Numbers

A number says what it measures. Its name ends with a quantity word such as `Count`, `Index`, `Number`, `Length`, `Size`, `Width`, `Height`, `Depth`, `Offset`, `Position`, `Limit`, `Total`, `Ms`, `Seconds`, `Hours`, `Bytes`, `Percent`, `Rows` or `Columns`, or starts with `num`.

`line`, `cursor` and `delta` are numbers whose unit lives only in the reader's head: a line number, a row index, a difference in rows. `lineNumber`, `cursorIndex` and `deltaRows` carry the unit with them, so an expression such as `cursorIndex + deltaRows` is checked by the reader without opening the declaration.

Every constant, variable and parameter whose type is `number` is checked. The name passes when it ends with one of the quantity words, when it starts with `num` followed by a capital letter, or when it is exactly one of the plain measures `width`, `height`, `depth`, `position`, `limit`, `total`, `seconds`, `ms` or `hours`, which are quantity words on their own. Screaming-case constants pass with the same words after an underscore: `MAX_WIDTH`, `RESERVED_ROWS`, `NUM_RETRIES`.

### Example

Consider bad code:

```
const line = position.line + 1
const RESERVED = 6
const move = (cursor: number, delta: number): number => cursor + delta
```

Replace with names that carry the unit:

```
const lineNumber = position.line + 1
const RESERVED_ROWS = 6
const move = (cursorIndex: number, deltaRows: number): number => cursorIndex + deltaRows
```

### Constraints

- $.declarationsNamed[?(@.type == 'number' && !@.name.match(/(^num[A-Z]|^NUM_|^(width|height|depth|position|limit|total|seconds|ms|hours|WIDTH|HEIGHT|DEPTH|POSITION|LIMIT|TOTAL|SECONDS|MS|HOURS)$|[a-z0-9](Count|Index|Number|Length|Size|Width|Height|Depth|Offset|Position|Limit|Total|Ms|Seconds|Hours|Bytes|Percent|Rows|Columns)$|_(COUNT|INDEX|NUMBER|LENGTH|SIZE|WIDTH|HEIGHT|DEPTH|OFFSET|POSITION|LIMIT|TOTAL|MS|SECONDS|HOURS|BYTES|PERCENT|ROWS|COLUMNS)$)/))]
- $.declarationsVariables[?(@.type == 'number' && !@.name.match(/(^num[A-Z]|^NUM_|^(width|height|depth|position|limit|total|seconds|ms|hours|WIDTH|HEIGHT|DEPTH|POSITION|LIMIT|TOTAL|SECONDS|MS|HOURS)$|[a-z0-9](Count|Index|Number|Length|Size|Width|Height|Depth|Offset|Position|Limit|Total|Ms|Seconds|Hours|Bytes|Percent|Rows|Columns)$|_(COUNT|INDEX|NUMBER|LENGTH|SIZE|WIDTH|HEIGHT|DEPTH|OFFSET|POSITION|LIMIT|TOTAL|MS|SECONDS|HOURS|BYTES|PERCENT|ROWS|COLUMNS)$)/))]
- $.functionParameters[?(@.type == 'number' && !@.name.match(/(^num[A-Z]|^(width|height|depth|position|limit|total|seconds|ms|hours)$|[a-z0-9](Count|Index|Number|Length|Size|Width|Height|Depth|Offset|Position|Limit|Total|Ms|Seconds|Hours|Bytes|Percent|Rows|Columns)$)/))]

## Reason: Factories

A function named `<noun>Of` is a projection: one argument is the subject, and the result is read or derived from it, as in `pageOf(pathname)`, `solutionNameOf(document)` or `contentTypeOf(filePath)`. It takes exactly one parameter.

A function with several independent parameters has no subject, so the name "the X of ___" has nothing to fill the blank. Its body derives nothing; it arranges the arguments into a shape. A reader who trusts the convention expects a cheap read of one thing and gets a constructor of a new thing. Once `Of` is used this way, it no longer tells the reader anything.

Every function and method whose name ends with `Of` is checked. It must declare exactly one parameter.

### Example

Consider bad code:

```
export const healthStatusOf = (
  uptimeSeconds: number,
  fyuldVersion: string,
  nodeVersion: string,
  checkedAt: Date
): HealthStatus => ({
  status: 'ok',
  uptimeSeconds: Math.floor(uptimeSeconds),
  fyuldVersion,
  nodeVersion,
  checkedAt: checkedAt.toISOString(),
})
```

Four scalars in. None of them is the thing whose health status this is. The result is built, not derived, and the name says derived. Either give the function its one subject, or name it for what it builds:

```
export const healthStatusOf = (probe: HealthProbe): HealthStatus => ({
  status: 'ok',
  uptimeSeconds: Math.floor(probe.uptimeSeconds),
  fyuldVersion: probe.fyuldVersion,
  nodeVersion: probe.nodeVersion,
  checkedAt: probe.checkedAt.toISOString(),
})
```

### Constraints

- $.declarationsNamed[?((@.kind == 'function' || @.kind == 'method') && @.name.match(/Of$/) && @.parameterCount != 1)]
