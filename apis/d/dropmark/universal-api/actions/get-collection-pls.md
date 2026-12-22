# Dropmark: Get Collection PLS



```
POST https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-collection-pls/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dropmark `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-collection-pls/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dropmark/actions/get-collection-pls/run', {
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
| `collectionKey` | string | yes | Collection-specific read-only key from Collection Settings > Advanced > JSON. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "format": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Raw PLS document returned by the collection export. |
| `format` | string | Feed format identifier. |

## Native endpoint

Through the native Dropmark API, this operation is `GET /{{args.collectionId}}.pls` (base URL `https://{{credentials.subdomain}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-collection-pls.md) for the provider-specific parameters and requirements.

