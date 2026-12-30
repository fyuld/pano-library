# Useful and Detailed Errors

## Preferences

- Points: 15
- Quality Criteria:
  - Readability

## Purpose

Errors should be informative, and contain enough information for engineering, security, and support to identify the issue and be able to address it.

## Reason: Errors Outside FyuldError

Errors should comply with RFC 7807 standard, so they contain required fields.

For this project, use subclasses of `FyuldError` declared in `@fyuld/ldm`. It implements RFC 7807 and has guards to prevent instantiation.

When extending the `FyuldError` class make sure to keep constructor protected, to ensure that instantiation is only possible via designated factory functions.

### Constraints

- $.declarationsErrors[?(!@.inheritancePath.includes('FyuldError'))]
