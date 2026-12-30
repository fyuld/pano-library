# File Name As Export Summary

## Preferences

- Points: 10
- Quality Criteria:
  - Readability
  - Auditability
  - AgentIntelligibility

## Purpose

Anyone, human or AI, should get an idea of what is in a file by glancing at its name, without opening it. A directory listing then reads as a summary of the module's exports.

A file name must tell what the file exports. A file that exports one thing is named exactly after it. A file that exports several things is named like an npm module, in kebab-case. A class or interface is always the only export of its file. `index.ts` files are exempt, they are governed by Barrel Files Are Re-Exports Only. Files with no exports are not checked.

## Reason: Class Or Interface Sharing A File

A class or interface is the only export of its file, so the file is named after it. Type aliases, enums, functions and constants may share a file.

### Example

Consider bad code:

```
// src/person.ts
export type PersonId = string
export class Person {}
```

Replace with one file per class and a kebab-case file for the rest:

```
// src/Person.ts
export class Person {}

// src/person-types.ts
export type PersonId = string
export type PersonName = string
```

### Constraints

- $.moduleExports[?(@.hasClassOrInterface && @.multipleExports)]

## Reason: Single Export Not Naming The File

A file with one export is named exactly after it, same casing. `export class Person` lives in `Person.ts`, `export const convertNumber` in `convertNumber.ts`.

### Constraints

- $.moduleExports[?(@.singleExport && @.fileStem != @.firstExport)]

## Reason: Several Exports Without Kebab Case

A file with several exports is named like an npm module, kebab-case. `export const addNumber` and `export const divideNumber` live in `math-ops.ts`.

### Constraints

- $.moduleExports[?(@.multipleExports && !@.isKebabCase)]
