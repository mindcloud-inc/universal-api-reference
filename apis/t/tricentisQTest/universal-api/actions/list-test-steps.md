# Tricentis qTest: List Test Steps

Retrieves test steps from Tricentis qTest.

```
POST https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-test-steps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tricentis qTest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-test-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "testCaseId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-test-steps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "testCaseId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | ID of the qTest project. |
| `testCaseId` | number | yes | ID of the Test Case. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "called_test_case": {},
      "description": "string",
      "expected": "string",
      "id": 1,
      "order": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> |  |
| `called_test_case` | object |  |
| `description` | string |  |
| `expected` | string |  |
| `id` | number |  |
| `order` | number |  |

## Native endpoint

Through the native Tricentis qTest API, this operation is `GET /projects/{projectId}/test-cases/{testCaseId}/test-steps` (base URL `https://mindcloudapps.qtestnet.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-test-steps.md) for the provider-specific parameters and requirements.

