# Launch27: Get Booking Form

Retrieves a booking form from Launch27.

```
POST https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-booking-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Launch27 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-booking-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launch27/actions/get-booking-form/run', {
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
      "content_areas": {},
      "headings": [
        {}
      ],
      "paragraphs": {},
      "settings": {},
      "system_fields": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content_areas` | object |  |
| `headings` | array<object> |  |
| `paragraphs` | object |  |
| `settings` | object |  |
| `system_fields` | object |  |

## Native endpoint

Through the native Launch27 API, this operation is `GET booking/form` (base URL `https://{{credentials.subdomain}}.launch27.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-booking-form.md) for the provider-specific parameters and requirements.

