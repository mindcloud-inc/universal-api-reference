# Gorgias: Retrieve Integration

Retrieves an integration from Gorgias.

```
POST https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-integration/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Gorgias `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-integration/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gorgias/actions/retrieve-integration/run', {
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
| `id` | string | yes | Integration ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "application_id": 1,
      "business_hours_id": 1,
      "created_datetime": "string",
      "deactivated_datetime": "string",
      "decoration": {},
      "description": "string",
      "http": {},
      "id": 1,
      "locked_datetime": "string",
      "managed": true,
      "meta": {},
      "name": "Ava Chen",
      "type": "string",
      "updated_datetime": "string",
      "uri": "string",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `application_id` | number |  |
| `business_hours_id` | number |  |
| `created_datetime` | string |  |
| `deactivated_datetime` | string |  |
| `decoration` | object |  |
| `description` | string |  |
| `http` | object |  |
| `id` | number |  |
| `locked_datetime` | string |  |
| `managed` | boolean |  |
| `meta` | object |  |
| `name` | string |  |
| `type` | string |  |
| `updated_datetime` | string |  |
| `uri` | string |  |
| `user` | object |  |

## Native endpoint

Through the native Gorgias API, this operation is `GET /integrations/:id` (base URL `https://{{credentials.subdomain}}.gorgias.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-integration.md) for the provider-specific parameters and requirements.

