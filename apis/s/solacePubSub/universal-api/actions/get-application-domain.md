# Solace PubSub+: Get Application Domain

Retrieves an application domain from Solace PubSub+.

```
POST https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-application-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Solace PubSub+ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-application-domain/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/solacePubSub/actions/get-application-domain/run', {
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
| `id` | string | yes | Application domain identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changedBy": "string",
      "createdBy": "string",
      "createdTime": "2026-05-07T12:00:00.000Z",
      "deletionProtected": true,
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "stats": {},
      "type": "string",
      "updatedTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changedBy` | string |  |
| `createdBy` | string |  |
| `createdTime` | date |  |
| `deletionProtected` | boolean |  |
| `description` | string |  |
| `id` | string |  |
| `name` | string |  |
| `stats` | object |  |
| `type` | string |  |
| `updatedTime` | date |  |

## Native endpoint

Through the native Solace PubSub+ API, this operation is `GET /api/v2/architecture/applicationDomains/{id}` (base URL `https://api.solace.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-application-domain.md) for the provider-specific parameters and requirements.

