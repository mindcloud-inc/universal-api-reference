# Svix: Update Connector

Updates a connector in Svix.

```
POST https://connect.mindcloud.co/v2/universal/apps/svix/actions/update-connector/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Svix `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/svix/actions/update-connector/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/svix/actions/update-connector/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "allowedEventTypes": [
        "string"
      ],
      "createdAt": "string",
      "description": "string",
      "featureFlags": [
        "string"
      ],
      "id": "string",
      "instructions": "string",
      "kind": "string",
      "logo": "string",
      "name": "Ava Chen",
      "orgId": "string",
      "productType": "string",
      "transformation": "string",
      "transformationUpdatedAt": "string",
      "uid": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowedEventTypes` | array<string> |  |
| `createdAt` | string |  |
| `description` | string |  |
| `featureFlags` | array<string> |  |
| `id` | string |  |
| `instructions` | string |  |
| `kind` | string |  |
| `logo` | string |  |
| `name` | string |  |
| `orgId` | string |  |
| `productType` | string |  |
| `transformation` | string |  |
| `transformationUpdatedAt` | string |  |
| `uid` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Svix API, this operation is `PUT /api/v1/connector/{connector_id}` (base URL `https://api.us.svix.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-connector.md) for the provider-specific parameters and requirements.

