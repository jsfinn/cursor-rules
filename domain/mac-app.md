MAC APP RULES:

- Follow platform conventions (SwiftUI/AppKit patterns).

- Keep UI logic separate from business logic.
- Use view models or controllers to manage state.

- Avoid heavy logic in views.

- Ensure responsiveness:
  - no blocking main thread
  - use async patterns where appropriate

- Structure for maintainability:
  - feature-based organization preferred

- Handle edge cases:
  - offline scenarios
  - error states
  - partial data

- Prefer native APIs over third-party dependencies unless justified.
