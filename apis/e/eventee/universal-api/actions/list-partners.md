# Eventee: List Partners

Retrieves partners from Eventee.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-partners/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-partners/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventee/actions/list-partners/run', {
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
      "address": "string",
      "company": "string",
      "description": "string",
      "email": "ava@example.com",
      "exhibitorInfo": {},
      "id": 1,
      "phone": "string",
      "sponsorInfo": {},
      "web": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | string | Partner address. |
| `company` | string | Partner company name. |
| `description` | string | Partner description. |
| `email` | string | Partner email. |
| `exhibitorInfo` | object | Exhibitor-specific info. |
| `id` | number | Partner ID. |
| `phone` | string | Partner phone number. |
| `sponsorInfo` | object | Sponsor-specific info. |
| `web` | string | Partner website URL. |

## Native endpoint

Through the native Eventee API, this operation is `GET /partners` (base URL `https://api.eventee.com/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-partners.md) for the provider-specific parameters and requirements.

