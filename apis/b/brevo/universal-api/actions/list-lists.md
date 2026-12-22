# Brevo: List Lists



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-lists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/list-lists/run', {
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
      "count": 1,
      "lists": [
        {
          "folderId": 1,
          "id": 1,
          "name": "Ava Chen",
          "totalBlacklisted": 1,
          "totalSubscribers": 1,
          "uniqueSubscribers": 1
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
| `count` | number |  |
| `lists[].folderId` | number |  |
| `lists[].id` | number |  |
| `lists[].name` | string |  |
| `lists[].totalBlacklisted` | number |  |
| `lists[].totalSubscribers` | number |  |
| `lists[].uniqueSubscribers` | number |  |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/contacts/lists` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lists.md) for the provider-specific parameters and requirements.

