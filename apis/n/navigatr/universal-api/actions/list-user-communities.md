# Navigatr: List User Communities



```
POST https://connect.mindcloud.co/v2/universal/apps/navigatr/actions/list-user-communities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Navigatr `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/navigatr/actions/list-user-communities/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/navigatr/actions/list-user-communities/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | Use 0 for the current user, or a specific user ID such as 19524 when needed. Default: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "banner_url": "https://example.com",
          "city": "string",
          "country": "string",
          "email": "ava@example.com",
          "enable_members": true,
          "external_url": "https://example.com",
          "featured": true,
          "id": 1,
          "image_url": "https://example.com",
          "is_default": true,
          "is_demo": true,
          "is_verified": true,
          "name": "Ava Chen",
          "organisation_name": "Ava Chen",
          "phone": "string",
          "short_name": "Ava Chen",
          "status": "string",
          "time_created": "2026-05-07T12:00:00.000Z",
          "time_updated": "2026-05-07T12:00:00.000Z",
          "time_verified": "2026-05-07T12:00:00.000Z",
          "type": "string",
          "url": "https://example.com"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].banner_url` | string | Community banner URL |
| `[].city` | string | Community city |
| `[].country` | string | Community country |
| `[].email` | string | Community email |
| `[].enable_members` | boolean | Whether community members are enabled |
| `[].external_url` | string | External website URL |
| `[].featured` | boolean | Whether this community is featured |
| `[].id` | number | Community ID |
| `[].image_url` | string | Community image URL |
| `[].is_default` | boolean | Whether this is the default community |
| `[].is_demo` | boolean | Whether this is a demo community |
| `[].is_verified` | boolean | Whether this community is verified |
| `[].name` | string | Community name |
| `[].organisation_name` | string | Organisation name |
| `[].phone` | string | Community phone number |
| `[].short_name` | string | Community short name |
| `[].status` | string | Community status |
| `[].time_created` | date | Creation timestamp |
| `[].time_updated` | date | Last update timestamp |
| `[].time_verified` | date | Verification timestamp |
| `[].type` | string | Community type |
| `[].url` | string | Public community URL |

## Native endpoint

Through the native Navigatr API, this operation is `GET /user_detail/:user_id/communities` (base URL `https://api.navigatr.app/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-user-communities.md) for the provider-specific parameters and requirements.

