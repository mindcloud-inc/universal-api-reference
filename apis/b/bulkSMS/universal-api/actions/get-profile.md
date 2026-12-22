# BulkSMS: Get Profile

Retrieves your account profile from BulkSMS.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/get-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BulkSMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulkSMS/actions/get-profile/run', {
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
      "commerce": {},
      "company": {},
      "created": "2026-05-07T12:00:00.000Z",
      "credits": {},
      "id": "string",
      "originAddresses": {},
      "quota": {},
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commerce` | object |  |
| `company` | object |  |
| `created` | date |  |
| `credits` | object |  |
| `id` | string |  |
| `originAddresses` | object |  |
| `quota` | object |  |
| `username` | string |  |

## Native endpoint

Through the native BulkSMS API, this operation is `GET /profile` (base URL `https://api.bulksms.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-profile.md) for the provider-specific parameters and requirements.

