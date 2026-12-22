# Bookvault: List Collections

Retrieves available collections from Bookvault.

```
POST https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-collections/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bookvault `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-collections/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bookvault/actions/list-collections/run', {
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
      "CollectionID": 1,
      "Description": "string",
      "Image": "string",
      "Name": "Ava Chen",
      "ShopifyID": 1,
      "Uploaded": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CollectionID` | number |  |
| `Description` | string |  |
| `Image` | string |  |
| `Name` | string |  |
| `ShopifyID` | number |  |
| `Uploaded` | boolean |  |

## Native endpoint

Through the native Bookvault API, this operation is `GET /Collections` (base URL `https://api.bookvault.app/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-collections.md) for the provider-specific parameters and requirements.

