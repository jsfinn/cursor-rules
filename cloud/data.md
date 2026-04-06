DATA DESIGN RULES:

- Model data based on access patterns.

- Prefer DynamoDB for:
  - high-scale
  - predictable access patterns

- Avoid joins in distributed systems.

- Be explicit about:
  - partition keys
  - access patterns
  - scaling implications
