# Test Strategy

## Test pyramid
- Unit tests: business rules and booking validation
- Integration tests: API/data interactions
- E2E tests: critical parent booking journey

## Priority
P0:
- Parent can find an LSA
- Parent can select an LSA
- Parent can confirm a valid booking

P1:
- Validation/error states
- Network failure handling
- Duplicate booking prevention

P2:
- Secondary UI states and edge cases

## Automation principle
Automate stable, high-value user journeys first. Keep business-rule validation at unit/integration level and reserve E2E tests for critical cross-layer behavior.
