# Gorgias: Retrieve Widget

Retrieves a widget from Gorgias.

```
POST https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-widget/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gorgias `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-widget/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-widget/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Widget ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "context": "string",
      "created_datetime": "string",
      "deactivated_datetime": "string",
      "id": 1,
      "integration_id": 1,
      "order": 1,
      "template": {},
      "type": "string",
      "updated_datetime": "string",
      "uri": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `context` | string |  |
| `created_datetime` | string |  |
| `deactivated_datetime` | string |  |
| `id` | number |  |
| `integration_id` | number |  |
| `order` | number |  |
| `template` | object |  |
| `type` | string |  |
| `updated_datetime` | string |  |
| `uri` | string |  |

## Native endpoint

Through the native Gorgias API, this operation is `GET /widgets/:id` (base URL `https://{{credentials.subdomain}}.gorgias.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-widget.md) for the provider-specific parameters and requirements.

