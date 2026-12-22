# ThingsBoard: Get Attributes

Retrieves attributes for a specific entity from ThingsBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-attributes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-attributes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entityType": "string",
    "entityId": "string",
    "params": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/get-attributes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entityType": "string",
      "entityId": "string",
      "params": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entityType` | string | yes | The ThingsBoard entity type, for example DEVICE. |
| `entityId` | string | yes | The ThingsBoard entity ID. |
| `params` | string | yes | Additional provider-specific telemetry query parameters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "key": "string",
          "lastUpdateTs": 1,
          "value": true
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].key` | string |  |
| `[].lastUpdateTs` | number |  |
| `[].value` | boolean |  |

## Native endpoint

Through the native ThingsBoard API, this operation is `GET /plugins/telemetry/:entityType/:entityId/values/attributes` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-attributes.md) for the provider-specific parameters and requirements.

