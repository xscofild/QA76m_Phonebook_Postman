# Phonebook REST API — Postman QA portfolio

Training project demonstrating API test design, request chaining and automated execution with Postman.

## Coverage

The exported collection contains **21 requests** and **29 explicit `pm.test(...)` calls** (static counts, not a passing test-run result).

| Area | Scenarios |
|---|---|
| Authentication | Valid login, wrong password/email, empty or malformed body, incorrect path |
| Contacts | Read, create, modify and delete |
| Negative testing | Missing or invalid token, invalid email, malformed body, incorrect paths and IDs |

Requests use environment variables `URL`, `token` and `id`. The collection includes response assertions and environment-variable chaining.

## Repository

- `Postman Collections/collection.json.json`: exported collection.
- `.github/workflows/main.yml`: Windows-based GitHub Actions workflow using the **Postman CLI** and a GitHub Actions secret.
- The current workflow references cloud collection and environment IDs; it is not a self-contained offline pipeline.

## Run locally

1. Import the collection into Postman.
2. Create a private environment with the authorized training API base URL (`URL`).
3. Review authentication requests and replace embedded sample credentials with your own dedicated test account. Do not use production credentials or real customer data.
4. Initialize `token` and `id` as empty environment variables and review how requests populate them.
5. Run the collection against an environment you are authorized to test.

## Current limitations

- The target is an external training API; availability and test data are not guaranteed.
- Authentication inputs need to be externalized into private variables before routine use.
- The latest passing execution has not been independently verified in this review.
- JSON Schema assertions, data-driven iteration files, a portable environment template and an exported CI report are planned improvements, not completed features.

## Author

**Serdar Kerimov** — [GitHub](https://github.com/xscofild) · [LinkedIn](https://www.linkedin.com/in/serdarkerimov/)
