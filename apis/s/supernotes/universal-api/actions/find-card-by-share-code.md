# Supernotes: Find Card By Share Code

Retrieves a Supernotes card by share code.

```
POST https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/find-card-by-share-code/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Supernotes `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/find-card-by-share-code/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "code": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supernotes/actions/find-card-by-share-code/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "code": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `code` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "card": {},
      "cardId": "string",
      "code": "string",
      "grantedPerms": 1,
      "id": "string",
      "ownerId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `card` | object |  |
| `cardId` | string |  |
| `code` | string |  |
| `grantedPerms` | number |  |
| `id` | string |  |
| `ownerId` | string |  |

## Native endpoint

Through the native Supernotes API, this operation is `GET /sharing/code/:code` (base URL `https://api.supernotes.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-card-by-share-code.md) for the provider-specific parameters and requirements.

