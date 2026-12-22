# Currents: Get Affected Test Executions



```
POST https://connect.mindcloud.co/v2/universal/apps/currents/actions/get-affected-test-executions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Currents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currents/actions/get-affected-test-executions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dateEnd": "string",
    "dateStart": "string",
    "projectId": "string",
    "signature": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currents/actions/get-affected-test-executions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dateEnd": "string",
      "dateStart": "string",
      "projectId": "string",
      "signature": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dateEnd` | string | yes |  |
| `dateStart` | string | yes |  |
| `projectId` | string | yes |  |
| `signature` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "executions": [
          {}
        ],
        "has_more": true
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.executions` | array<object> |  |
| `data.has_more` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native Currents API, this operation is `GET /actions/tests/:signature` (base URL `https://api.currents.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-affected-test-executions.md) for the provider-specific parameters and requirements.

