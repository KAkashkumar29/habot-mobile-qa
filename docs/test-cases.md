# Parent–LSA Booking Test Cases

## Critical User Journey

| Test Case ID | Scenario                        | Expected Result                                     | Priority |
| ------------ | ------------------------------- | --------------------------------------------------- | -------- |
| TC-001       | Parent opens the application    | Application launches successfully                   | P0       |
| TC-002       | Parent selects "Find an LSA"    | Available Learning Support Assistants are displayed | P0       |
| TC-003       | Parent selects an LSA           | Selected LSA details are displayed correctly        | P0       |
| TC-004       | Parent starts a valid booking   | Booking screen is displayed with the selected LSA   | P0       |
| TC-005       | Parent confirms a valid booking | Booking confirmation is displayed                   | P0       |

## Negative and Error Scenarios

| Test Case ID | Scenario                                                         | Expected Result                                                                  | Priority |
| ------------ | ---------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------- |
| TC-006       | Parent attempts to continue without required booking information | Appropriate validation message is displayed                                      | P1       |
| TC-007       | Booking request fails because of a network/server error          | Clear error message is displayed and the user can recover                        | P1       |
| TC-008       | Parent attempts to create a duplicate booking                    | Duplicate booking is prevented or handled according to the defined business rule | P1       |

## Accessibility Scenarios

| Test Case ID | Scenario                                           | Expected Result                                                                 | Priority |
| ------------ | -------------------------------------------------- | ------------------------------------------------------------------------------- | -------- |
| TC-009       | Navigate the booking journey using a screen reader | Important controls have meaningful accessible names and are announced correctly | P1       |
| TC-010       | Increase system text size                          | Content remains readable and usable without unintended clipping                 | P1       |
| TC-011       | Inspect interactive controls                       | Touch targets and focus order support accessible interaction                    | P1       |
