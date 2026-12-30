# Barrel Files Are Re-Exports Only

## Preferences

- Points: 10
- Quality Criteria:
  - Readability

## Purpose

Barrel files stay pure pass-throughs so imports do not pull in side effects or hide implementation.

## Reason: Logic In Index Files

index.ts files should contain only re-export statements, no logic.

Use only `export { ... } from '...'` or `export * from '...'` statements in index.ts files. Move any logic, local declarations, or direct imports to non-index source files.

### Constraints

- $.indexFiles[?(@.imports > 0 || @.declarations > 0 || @.exports > 0)]
