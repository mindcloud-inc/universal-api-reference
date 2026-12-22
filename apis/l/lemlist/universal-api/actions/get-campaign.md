# lemlist: Get Campaign

Retrieves a specific campaign from lemlist.

```
POST https://connect.mindcloud.co/v2/universal/apps/lemlist/actions/get-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a lemlist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lemlist/actions/get-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "67618ad126d28d06429eb1c4"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lemlist/actions/get-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "67618ad126d28d06429eb1c4"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | The ID of the campaign to retrieve. Example: `67618ad126d28d06429eb1c4`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "creator": {
        "userEmail": "ava@example.com",
        "userId": "string"
      },
      "id": "string",
      "name": "Ava Chen",
      "senders": [
        "string"
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `creator` | object |  |
| `creator.userEmail` | string |  |
| `creator.userId` | string |  |
| `id` | string |  |
| `name` | string |  |
| `senders` | array<string> |  |
| `status` | string |  |

## Native endpoint

Through the native lemlist API, this operation is `GET /campaigns/:campaignId` (base URL `https://api.lemlist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign.md) for the provider-specific parameters and requirements.

