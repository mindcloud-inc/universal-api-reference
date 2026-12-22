# Vybit: Get Public Vybit by Subscription Key



```
POST https://connect.mindcloud.co/v2/universal/apps/vybit/actions/get-public-vybit-by-subscription-key/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vybit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vybit/actions/get-public-vybit-by-subscription-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vybit/actions/get-public-vybit-by-subscription-key/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | The subscription key for the public vybit. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "following": true,
      "imageUrl": "https://example.com",
      "key": "string",
      "linkUrl": "https://example.com",
      "name": "Ava Chen",
      "ownerName": "Ava Chen",
      "soundKey": "string",
      "soundType": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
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
| `following` | boolean |  |
| `imageUrl` | string |  |
| `key` | string |  |
| `linkUrl` | string |  |
| `name` | string |  |
| `ownerName` | string |  |
| `soundKey` | string |  |
| `soundType` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Vybit API, this operation is `GET /subscription/{{key}}` (base URL `https://api.vybit.net/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-public-vybit-by-subscription-key.md) for the provider-specific parameters and requirements.

