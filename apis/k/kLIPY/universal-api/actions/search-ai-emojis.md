# KLIPY: Search AI Emojis

Finds AI emojis in KLIPY by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/kLIPY/actions/search-ai-emojis/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KLIPY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kLIPY/actions/search-ai-emojis/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kLIPY/actions/search-ai-emojis/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contentFilter` | string | no |  |
| `customerId` | string | yes |  |
| `formatFilter` | string | no |  |
| `locale` | string | no |  |
| `page` | string | no |  |
| `perPage` | string | no |  |
| `query` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native KLIPY API returns.

## Native endpoint

Through the native KLIPY API, this operation is `GET /api/v1/:app_key/emojis/search` (base URL `https://api.klipy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-ai-emojis.md) for the provider-specific parameters and requirements.

