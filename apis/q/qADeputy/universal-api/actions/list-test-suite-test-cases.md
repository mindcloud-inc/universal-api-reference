# QADeputy: List Test Suite Test Cases

Retrieves test cases in a QADeputy test suite.

```
POST https://connect.mindcloud.co/v2/universal/apps/qADeputy/actions/list-test-suite-test-cases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QADeputy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/qADeputy/actions/list-test-suite-test-cases/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "testSuiteId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/qADeputy/actions/list-test-suite-test-cases/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "testSuiteId": 1
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `testSuiteId` | number | yes | Required QADeputy test_suite_id whose test cases should be listed. |
| `testCaseStatus` | list | no | Optional test case status filter. The docs show archived as an example. One of: `0`, `1`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `testFeatureId` | number | no | Optional test feature filter ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deletedAt": "string",
      "expectedResults": "string",
      "lastRunTime": "string",
      "name": "Ava Chen",
      "preconditions": "string",
      "referenceId": "string",
      "specifications": "string",
      "testCaseId": 1,
      "testCaseSteps": "string",
      "testFeature": "string",
      "testFeatureId": 1,
      "testSuite": "string",
      "time": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `deletedAt` | string |  |
| `expectedResults` | string |  |
| `lastRunTime` | string |  |
| `name` | string |  |
| `preconditions` | string |  |
| `referenceId` | string |  |
| `specifications` | string |  |
| `testCaseId` | number |  |
| `testCaseSteps` | string |  |
| `testFeature` | string |  |
| `testFeatureId` | number |  |
| `testSuite` | string |  |
| `time` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native QADeputy API, this operation is `GET /test-suites/:testSuiteId/test-cases` (base URL `https://app.qadeputy.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-test-suite-test-cases.md) for the provider-specific parameters and requirements.

