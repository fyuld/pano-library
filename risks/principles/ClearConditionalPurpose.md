# Clear Conditional Purpose

## Preferences

- Points: 20
- Quality Criteria:
  - Readability

## Purpose

AIs and Humans should have no problem understanding the product level, architecture level, or business level decision behind each logical fork.

## Reason: Multi-Term Conditions

Conditional expressions should be clear to follow and simple to understand. Use purposefully named variables and constants instead of multiple checks.

When more than one term is needed to decide something, declare self-documenting constant to ensure that code is easy to understand.

### Example

Consider bad code:

```
if(session.exist() && (session.ttl < currentTime ||  StaticStorage.isSecurityAlert())) {
  logout();
}
```

Replace with good and self documenting code:

```
const isSessionExpired = session.exist() && session.ttl < currentTime
const isForcedLogout = session.exists() && StaticStorage.isSecurityAlert()

if (isSessionExpired) {
  logout();
} else if (isForcedLogout) {
  logout();
}
```

Latter example documents code through variable name, and makes sure that whoever edits the code, human or AI has clear idea what happend.

Now we also know all the reasons why user might be logged out, either session expired, or there was security alert that invalidated sessions.

### Constraints

- $.complexConditionalExpressions[*]
