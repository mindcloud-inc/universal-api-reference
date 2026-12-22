# IssueBadge: List Badges



```
POST https://connect.mindcloud.co/v2/universal/apps/issueBadge/actions/list-badges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IssueBadge `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/issueBadge/actions/list-badges/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/issueBadge/actions/list-badges/run', {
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
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | Encrypted badge ID |
| `name` | string | Badge name |

## Native endpoint

Through the native IssueBadge API, this operation is `GET /badge/getall` (base URL `https://app.issuebadge.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-badges.md) for the provider-specific parameters and requirements.

