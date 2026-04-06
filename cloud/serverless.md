SERVERLESS RULES:

- Prefer Lambda for compute unless there is a clear reason not to.

- Design for:
  - stateless execution
  - idempotency
  - short-lived operations

- Use event-driven patterns where appropriate.

- Be mindful of cold starts and latency.
