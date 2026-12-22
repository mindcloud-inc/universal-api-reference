# DirectIQ: Get a segment

Retrieves a segment from DirectIQ by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-segment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DirectIQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-segment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/directiq/actions/get-a-segment/run', {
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
      "filterJson": [
        [
          {}
        ]
      ],
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filterJson[]` | array<object> |  |
| `filterJson[].andOr` | number |  |
| `filterJson[].field` | string |  |
| `filterJson[].filter` | number |  |
| `filterJson[].filterValue` | string |  |
| `filterJson[].group` | number |  |
| `id` | number |  |
| `name` | string |  |

## Native endpoint

Through the native DirectIQ API, this operation is `GET /contacts/segment/get/{id}` (base URL `https://rest.directiq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-segment.md) for the provider-specific parameters and requirements.

