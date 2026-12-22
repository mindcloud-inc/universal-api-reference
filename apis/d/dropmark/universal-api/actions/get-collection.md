# Dropmark: Get Collection



```
POST https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": 1,
    "collectionKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-collection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": 1,
      "collectionKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | number | yes | Numeric Dropmark collection identifier. |
| `collectionKey` | string | yes | Collection-specific read-only key from Collection Settings > Advanced > JSON. Required for private collections unless you use basic auth outside this app contract. |
| `callback` | string | no | Optional JSONP callback name supported by Dropmark collection JSON feeds. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": 1,
      "items": [
        {}
      ],
      "name": "Ava Chen",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Collection description. |
| `id` | number | Collection identifier. |
| `items` | array<object> | Items returned in the collection payload when present. |
| `name` | string | Collection name. |
| `url` | string | Collection URL. |

## Native endpoint

Through the native Dropmark API, this operation is `GET /{{args.collectionId}}.json` (base URL `https://{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-collection.md) for the provider-specific parameters and requirements.

