# <img src="https://images.mindcloud.co/apps/icons/qadeputy_1776355025859.jpeg" alt="QADeputy logo" width="28" height="28"> QADeputy: Universal API

QADeputy provides public API access to core QADeputy test management resources, including test runs, test suites, test cases, test results, users, products, and test case statuses.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/qADeputy/latest
- **Category:** IT Operations / Developer Tools
- **Actions:** 19
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://qadeputy.com/
- **Vendor API docs:** https://apidocs.qadeputy.com/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Products](actions/list-products.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qADeputy/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (19)

### Product

| Action | Operation | Description |
| --- | --- | --- |
| [List Products](actions/list-products.md) | read | Retrieves products from QADeputy. |

### Test Case

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test Suite Test Case](actions/create-test-suite-test-case.md) | create | Creates a test case in a QADeputy test suite. |
| [Get Test Suite Test Case](actions/get-test-suite-test-case.md) | read | Retrieves a test case from a QADeputy test suite. |
| [List Test Run Test Cases](actions/list-test-run-test-cases.md) | read | Retrieves test cases in a QADeputy test run. |
| [List Test Suite Test Cases](actions/list-test-suite-test-cases.md) | read | Retrieves test cases in a QADeputy test suite. |
| [Update Test Run Test Case](actions/update-test-run-test-case.md) | update | Updates a test case in a QADeputy test run. |
| [Update Test Suite Test Case](actions/update-test-suite-test-case.md) | update | Updates a test case in a QADeputy test suite. |

### Test Case Status

| Action | Operation | Description |
| --- | --- | --- |
| [List Test Case Statuses](actions/list-test-case-statuses.md) | read | Retrieves test case statuses from QADeputy. |

### Test Result

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test Result](actions/create-test-result.md) | create | Creates a test result for a QADeputy test case. |
| [List Test Results](actions/list-test-results.md) | read | Retrieves test results for a QADeputy test case. |

### Test Run

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test Run](actions/create-test-run.md) | create | Creates a new test run in QADeputy. |
| [Get Test Run](actions/get-test-run.md) | read | Retrieves a test run from QADeputy. |
| [List Test Runs](actions/list-test-runs.md) | read | Retrieves test runs from QADeputy. |
| [Update Test Run](actions/update-test-run.md) | update | Updates an existing test run in QADeputy. |

### Test Suite

| Action | Operation | Description |
| --- | --- | --- |
| [Create Test Suite](actions/create-test-suite.md) | create | Creates a new test suite in QADeputy. |
| [Get Test Suite](actions/get-test-suite.md) | read | Retrieves a test suite from QADeputy. |
| [List Test Suites](actions/list-test-suites.md) | read | Retrieves test suites from QADeputy. |
| [Update Test Suite](actions/update-test-suite.md) | update | Updates an existing test suite in QADeputy. |

### User

| Action | Operation | Description |
| --- | --- | --- |
| [List Users](actions/list-users.md) | read | Retrieves users from QADeputy. |

