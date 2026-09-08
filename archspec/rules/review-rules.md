# Adversarial Review Rules

Review from the perspective that the proposed architecture is probably wrong in at least one important way.

Do not merely restate the design.

For each material behavior, ask:

1. What happens if this executes twice?
2. What happens if two actors execute it concurrently?
3. What happens if the process crashes halfway through?
4. What happens if an external provider succeeds but the local process times out?
5. What happens if an event/job is delivered twice or out of order?
6. Can a tenant reference another tenant's identifier?
7. Can a permission be used without correct resource scoping?
8. Can current configuration silently alter historical truth?
9. Can a user see data they should not see through serializers, validation, logs, exports, notifications, URLs, or errors?
10. Can an operator recover the system when automation fails?
11. Is an invariant enforced only in UI/application validation when the database could protect it?
12. Can effective-date/timezone boundaries produce two valid rules or no valid rule?
13. Does any generic abstraction hide important transaction or authorization behavior?
14. Has complexity been introduced for hypothetical future scale rather than current requirements?

Classify findings as BLOCKER, MAJOR, or MINOR and state a concrete failure scenario.
