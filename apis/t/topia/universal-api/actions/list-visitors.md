# Topia: List Visitors

Retrieves visitors from a Topia world.

```
POST https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-visitors/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Topia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-visitors/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "urlSlug": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-visitors/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "urlSlug": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `urlSlug` | string | yes | Topia world URL slug. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "displayName": "Ava Chen",
      "hidden": true,
      "isAdmin": true,
      "isMobile": true,
      "lastUpdate": 1,
      "moveFrom": {},
      "moveTo": {},
      "profile": {},
      "username": "Ava Chen",
      "visitorId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `displayName` | string |  |
| `hidden` | boolean |  |
| `isAdmin` | boolean |  |
| `isMobile` | boolean |  |
| `lastUpdate` | number |  |
| `moveFrom` | object |  |
| `moveTo` | object |  |
| `profile` | object |  |
| `username` | string |  |
| `visitorId` | number |  |

## Native endpoint

Through the native Topia API, this operation is `GET /v1/world/:urlSlug/visitors` (base URL `https://api.topia.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-visitors.md) for the provider-specific parameters and requirements.

