# Phonebook REST API — Postman QA portfolio

Training project with **21 requests** and **34 explicit pm.test calls** (static counts, not a passing test-run result).

## Coverage
Authentication, contact CRUD, missing/invalid authorization, invalid input and incorrect endpoints. The collection creates a uniquely identified test contact and only uses its matching ID for modification and deletion. The test target must be an authorized environment and a dedicated disposable account.

## Run locally
1. Import `Postman Collections/collection.json.json` and `postman-environment.example.json`.
2. Fill in URL, API_EMAIL and API_PASSWORD in your private environment. Never publish those values.
3. Run the entire collection in order. Optional MAX_RESPONSE_MS enables a timing assertion.

Or use Newman with a private environment file:
```bash
npx --yes --package=newman@6.2.1 newman run "Postman Collections/collection.json.json" -e private-environment.json --bail --reporters cli,junit --reporter-junit-export newman.xml
```

## CI
Manually dispatch the GitHub Actions workflow after adding API_BASE_URL, API_EMAIL and API_PASSWORD to repository secrets. It executes the exported collection and uploads JUnit results. Previously committed credentials require rotation; they remain in Git history.

## Limitations
Integration execution has not yet been verified after these changes. The external training API must be reachable and its contract must match the assertions. JSON Schema assertions and data-driven iteration files are not included.

## Author
**Serdar Kerimov** — [GitHub](https://github.com/xscofild) · [LinkedIn](https://www.linkedin.com/in/serdarkerimov/)
