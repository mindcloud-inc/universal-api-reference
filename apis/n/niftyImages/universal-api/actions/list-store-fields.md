# NiftyImages: Get Store Fields

Retrieves data store fields from NiftyImages.

```
POST https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/list-store-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a NiftyImages `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/list-store-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/niftyImages/actions/list-store-fields/run', {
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
      "date_input_format": "string",
      "name": "Ava Chen",
      "type": "string",
      "unique": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date_input_format` | string |  |
| `name` | string |  |
| `type` | string |  |
| `unique` | boolean |  |

## Native endpoint

Through the native NiftyImages API, this operation is `GET /Store` (base URL `https://api.niftyimages.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-store-fields.md) for the provider-specific parameters and requirements.

