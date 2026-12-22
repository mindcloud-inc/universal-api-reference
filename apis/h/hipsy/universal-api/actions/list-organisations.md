# Hipsy: List Organisations

Retrieves organisations from Hipsy.

```
POST https://connect.mindcloud.co/v2/universal/apps/hipsy/actions/list-organisations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hipsy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hipsy/actions/list-organisations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hipsy/actions/list-organisations/run', {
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
      "id": 1,
      "logo": "string",
      "name": "Ava Chen",
      "slug": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `logo` | string |  |
| `name` | string |  |
| `slug` | string |  |

## Native endpoint

Through the native Hipsy API, this operation is `GET /organisations/index` (base URL `https://api.hipsy.nl/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-organisations.md) for the provider-specific parameters and requirements.

