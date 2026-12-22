# Celigo: Get Flow Error Summary



```
POST https://connect.mindcloud.co/v2/universal/apps/celigo/actions/get-flow-error-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Celigo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/celigo/actions/get-flow-error-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "flowId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/celigo/actions/get-flow-error-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "flowId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `flowId` | list<string> | yes | Flow to summarize open errors for, per step. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `toolImportId` | string | no | Summarize the tool chain of this ToolImport step instead of the flow steps. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "expOrImpId": "string",
      "numError": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `expOrImpId` | string |  |
| `numError` | number |  |

## Native endpoint

Through the native Celigo API, this operation is `GET /flows/:flowId/errors` (base URL `https://{{credentials.apiHost}}/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-flow-error-summary.md) for the provider-specific parameters and requirements.

