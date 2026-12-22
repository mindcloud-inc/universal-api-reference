# Lightfunnels: Update Collection



```
POST https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/update-collection/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightfunnels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/update-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightfunnels/actions/update-collection/run', {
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
      "updateCollection": {
        "id": "string",
        "name": "Ava Chen",
        "slug": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `updateCollection` | object | Updated collection. |
| `updateCollection.id` | string | Collection id. |
| `updateCollection.name` | string | Collection name. |
| `updateCollection.slug` | string | Collection slug. |

## Native endpoint

Through the native Lightfunnels API, this operation is `POST /api/v2` (base URL `https://services.lightfunnels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-collection.md) for the provider-specific parameters and requirements.

