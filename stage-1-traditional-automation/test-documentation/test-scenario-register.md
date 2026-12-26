# CleanCity – Test Scenario Register

## Document Information

| Field | Details |
|---|---|
| Project Name | CleanCity – Waste Management Application |
| Document Type | Test Scenario Register |
| Testing Type | Functional, UI, Validation, Negative, Boundary, Access Control, Integration |
| Automation Tool | Playwright |
| Environment | Local Development |
| Base URL | http://localhost:3000 |
| Document Version | 1.0 |
| Document Status | Draft |

---

## 1. Home / Landing Page

| Scenario ID | Test Scenario | Test Type | Priority | Status |
|---|---|---|---|---|
| TS-HOME-001 | Verify that the landing page loads successfully. | Functional | High | Passed |
| TS-HOME-002 | Verify the page heading and main content. | UI | Medium | Passed |
| TS-HOME-003 | Verify navigation links redirect to their correct pages. | Functional | High | Passed |
| TS-HOME-004 | Verify that the Schedule Pickup button navigates to the pickup form. | Functional | High | Passed |
| TS-HOME-005 | Verify page layout on desktop, tablet and mobile screens. | Responsive | Medium | Passed |

## 2. Pickup Request Module

| Scenario ID | Test Scenario | Test Type | Priority | Status |
|---|---|---|---|---|
| TS-PICK-001 | Verify successful submission using valid pickup request details. | Positive | Critical | Passed |
| TS-PICK-002 | Verify form submission when all required fields are empty. | Negative / Validation | High | Passed |
| TS-PICK-003 | Verify validation when individual required fields are missing. | Validation | High | Passed |
| TS-PICK-004 | Verify date field behaviour when an invalid or past date is entered. | Validation | High | Not Executed |
| TS-PICK-005 | Verify submission with invalid or unsupported input values. | Negative | High | Not Executed |
| TS-PICK-006 | Verify handling of minimum and maximum permitted input lengths. | Boundary | Medium | Not Executed |
| TS-PICK-007 | Verify that the correct success or error message is displayed after submission. | Functional | High | Not Executed |
| TS-PICK-008 | Verify whether submitted pickup details appear in the Dashboard. | Integration | High | Not Executed |
| TS-PICK-009 | Verify form behaviour when long text is entered into input fields. | Boundary / UI | Medium | Not Executed |

## 3. Dashboard Module

| Scenario ID | Test Scenario | Test Type | Priority | Status |
|---|---|---|---|---|
| TS-DASH-001 | Verify that the Dashboard loads successfully. | Functional | High | Passed |
| TS-DASH-002 | Verify that pickup requests are displayed correctly. | Functional | High | Not Executed |
| TS-DASH-003 | Verify filtering pickup requests by status. | Functional | High | Not Executed |
| TS-DASH-004 | Verify filtering pickup requests by location. | Functional | High | Not Executed |
| TS-DASH-005 | Verify that the displayed request information is accurate. | Data Validation | High | Not Executed |
| TS-DASH-006 | Verify Dashboard behaviour when no matching requests are available. | Negative | Medium | Not Executed |
| TS-DASH-007 | Verify Dashboard access for unauthenticated users. | Access Control | High | Not Executed |
| TS-DASH-008 | Verify Dashboard layout on different screen sizes. | Responsive | Medium | Not Executed |

## 4. Feedback Module

| Scenario ID | Test Scenario | Test Type | Priority | Status |
|---|---|---|---|---|
| TS-FEED-001 | Verify successful feedback submission using valid details. | Positive | High | Not Executed |
| TS-FEED-002 | Verify submission with all required fields empty. | Negative / Validation | High | Not Executed |
| TS-FEED-003 | Verify validation of an invalid request ID. | Validation | High | Not Executed |
| TS-FEED-004 | Verify feedback submission using a non-existing request ID. | Negative | High | Not Executed |
| TS-FEED-005 | Verify validation of invalid feedback input values. | Negative | Medium | Not Executed |
| TS-FEED-006 | Verify that the appropriate confirmation message appears after submission. | Functional | High | Not Executed |
| TS-FEED-007 | Verify behaviour when long feedback text is submitted. | Boundary | Medium | Not Executed |

## 5. Admin Module

| Scenario ID | Test Scenario | Test Type | Priority | Status |
|---|---|---|---|---|
| TS-ADM-001 | Verify that an authenticated admin can access the Admin page. | Access Control | Critical | Not Executed |
| TS-ADM-002 | Verify that pickup requests are displayed in the Admin interface. | Functional | High | Not Executed |
| TS-ADM-003 | Verify that an admin can update a pickup request status. | Functional | Critical | Not Executed |
| TS-ADM-004 | Verify that updated request status is reflected correctly in the interface. | Data Validation | High | Not Executed |
| TS-ADM-005 | Verify that updated request status persists after refreshing the page. | Persistence | High | Not Executed |
| TS-ADM-006 | Verify that a normal user cannot access the Admin page. | Access Control | Critical | Not Executed |
| TS-ADM-007 | Verify that an unauthenticated user cannot access the Admin page. | Access Control | Critical | Not Executed |
| TS-ADM-008 | Verify Admin interface behaviour when no pickup requests exist. | Negative | Medium | Not Executed |

## 6. Authentication Module

| Scenario ID | Test Scenario | Test Type | Priority | Status |
|---|---|---|---|---|
| TS-AUTH-001 | Verify successful login using the current demo authentication behaviour. | Positive | Critical | Not Executed |
| TS-AUTH-002 | Verify login behaviour with empty email and password fields. | Validation | High | Not Executed |
| TS-AUTH-003 | Verify login behaviour with invalid email format. | Validation | High | Not Executed |
| TS-AUTH-004 | Verify whether the demo login accepts an arbitrary password and record this authentication limitation. | Functional / Security Observation | High | Not Executed |
| TS-AUTH-005 | Verify successful user registration with valid details. | Positive | High | Not Executed |
| TS-AUTH-006 | Verify registration validation for missing required fields. | Validation | High | Not Executed |
| TS-AUTH-007 | Verify that a normal user receives the correct access permissions. | Access Control | Critical | Not Executed |
| TS-AUTH-008 | Verify logout functionality and session removal. | Functional | High | Not Executed |
| TS-AUTH-009 | Verify that protected pages require authentication. | Access Control | Critical | Not Executed |

## 7. Cross-Module / Integration Testing

| Scenario ID | Test Scenario | Test Type | Priority | Status |
|---|---|---|---|---|
| TS-INT-001 | Verify that a newly submitted pickup request is available in the Dashboard. | Integration | High | Not Executed |
| TS-INT-002 | Verify that an Admin status update is reflected wherever the request status is displayed. | Integration | High | Not Executed |
| TS-INT-003 | Verify that user data remains consistent after page navigation and refresh. | Data Persistence | High | Not Executed |
| TS-INT-004 | Verify that logout prevents access to protected pages. | Access Control | Critical | Not Executed |

---

## 8. Test Scenario Summary

| Metric | Count |
|---|---:|
| Total Proposed Scenarios | 50 |
| Passed | 9 |
| Failed | 0 |
| Not Executed | 41 |
| Blocked | 0 |
| Not Applicable | 0 |

---

