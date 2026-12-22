# Testfuse: List Assessments

Retrieves assessments from Testfuse by assessment spec.

```
POST https://connect.mindcloud.co/v2/universal/apps/testfuse/actions/list-assessments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testfuse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testfuse/actions/list-assessments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "specId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testfuse/actions/list-assessments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "specId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assessStatus` | string | no |  |
| `page` | number | no |  |
| `search` | string | no |  |
| `size` | number | no |  |
| `sort` | string | no |  |
| `sortDirection` | string | no |  |
| `specId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "result": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `result` | array<object> |  |

## Native endpoint

Through the native Testfuse API, this operation is `GET /v1/assessments/` (base URL `https://gateway.testfuse.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-assessments.md) for the provider-specific parameters and requirements.

