# Ubidots: Get Variable



```
POST https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/get-variable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ubidots `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/get-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variableId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/get-variable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variableId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variableId` | string | yes | The Ubidots variable ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "device": {},
      "id": "string",
      "label": "string",
      "lastValue": {},
      "name": "Ava Chen",
      "properties": {},
      "tags": [
        "string"
      ],
      "type": "string",
      "unit": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `device` | object |  |
| `id` | string |  |
| `label` | string |  |
| `lastValue` | object |  |
| `name` | string |  |
| `properties` | object |  |
| `tags` | array<string> |  |
| `type` | string |  |
| `unit` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Ubidots API, this operation is `GET /variables/:variable_id/` (base URL `https://industrial.api.ubidots.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-variable.md) for the provider-specific parameters and requirements.

