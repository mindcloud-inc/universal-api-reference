# Plausible Analytics: Delete Guest

Deletes a guest invitation or membership from a Plausible Analytics site.

```
POST https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/delete-guest/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Plausible Analytics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/delete-guest/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/plausibleAnalytics/actions/delete-guest/run', {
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
      "deleted": true,
      "email": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `email` | string |  |

## Native endpoint

Through the native Plausible Analytics API, this operation is `DELETE /api/v1/sites/guests/:email` (base URL `https://plausible.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-guest.md) for the provider-specific parameters and requirements.

