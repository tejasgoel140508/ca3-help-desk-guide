# Product Requirements Document

## 1. Product Summary

Campus Help Desk is a simple guide that tells students and campus staff where to find support and when the help desk opens.

## 2. Problem

Campus users need a reliable, easy-to-find place to locate support and confirm help-desk availability.

## 3. Target Users

- Students seeking campus assistance.
- Faculty or staff looking for the support contact route.
- Repository maintainers responsible for keeping support information accurate.

## 4. Goals

- Make the help-desk contact page discoverable.
- Clearly communicate the help-desk operating day and opening time.
- Keep the source of support information small and maintainable.

## 5. Functional Requirements

### FR-1: Display the contact page

The product must provide the contact page route as `/contact`.

### FR-2: Display the operating day

The product must identify Monday as an operating day.

### FR-3: Display the opening time

The product must identify the opening time as `09:00` in 24-hour format.

### FR-4: Maintain support details

Maintainers must be able to update support details in `support.md` using the existing key/value format.

## 6. Non-Functional Requirements

- **Accuracy:** Published details must match `support.md`.
- **Usability:** The user-facing information must be concise and easy to understand.
- **Maintainability:** The configuration must remain human-readable.
- **Security:** No credentials or private environment values should be stored in support documentation.
- **Compatibility:** The static content must be readable without a framework or database.

## 7. Success Metrics

- 100% of required support fields are present and correctly formatted.
- Users can locate `/contact` from the repository documentation.
- Monday and `09:00` are consistently represented wherever support availability is displayed.
- Support detail updates require changing only the relevant source content.

## 8. Constraints

- The current implementation has no web server or user interface.
- `script.js` is currently empty.
- The repository has no database or external service integration.
- The project is static and limited to informational content.

## 9. Out of Scope

- Ticket creation and tracking.
- Authentication or account management.
- Contact forms.
- Real-time queue or staff availability.
- Notifications and escalation workflows.
- Multi-language support.

## 10. Release Acceptance Criteria

- This repository includes `HLD.md`, `LLd.md`, and `PRD.md`.
- The documents accurately describe the implemented static support system.
- Support details match `support.md`.
- No requirements are claimed as implemented when they are only proposed for future work.

