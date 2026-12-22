# ThingsBoard: List Relation Infos



```
POST https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/list-relation-infos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ThingsBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/list-relation-infos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromId": "string",
    "fromType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/thingsBoard/actions/list-relation-infos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromId": "string",
      "fromType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromId` | string | yes | The source entity ID. |
| `fromType` | string | yes | The source entity type, for example DEVICE. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "from": {
            "entityType": "string",
            "id": "string"
          },
          "fromName": "Ava Chen",
          "to": {
            "entityType": "string",
            "id": "string"
          },
          "toName": "Ava Chen",
          "type": "string",
          "typeGroup": "string",
          "version": 1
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
| `[].from.entityType` | string |  |
| `[].from.id` | string |  |
| `[].fromName` | string |  |
| `[].to.entityType` | string |  |
| `[].to.id` | string |  |
| `[].toName` | string |  |
| `[].type` | string |  |
| `[].typeGroup` | string |  |
| `[].version` | number |  |

## Native endpoint

Through the native ThingsBoard API, this operation is `GET /relations/info` (base URL `{{credentials.baseUrl}}/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-relation-infos.md) for the provider-specific parameters and requirements.

