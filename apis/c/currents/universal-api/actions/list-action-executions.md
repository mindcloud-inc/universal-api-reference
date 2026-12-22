# Currents: List Action Executions



```
POST https://connect.mindcloud.co/v2/universal/apps/currents/actions/list-action-executions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Currents `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/currents/actions/list-action-executions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "actionId": "string",
    "dateEnd": "string",
    "dateStart": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/currents/actions/list-action-executions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "actionId": "string",
      "dateEnd": "string",
      "dateStart": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `actionId` | string | yes |  |
| `dateEnd` | string | yes |  |
| `dateStart` | string | yes |  |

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

Through the native Currents API, this operation is `GET /actions/:actionId/tests` (base URL `https://api.currents.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-action-executions.md) for the provider-specific parameters and requirements.

