# Helpjuice: List Backups

Retrieves backups from Helpjuice.

```
POST https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-backups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Helpjuice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-backups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/list-backups/run', {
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
      "backups": [
        {}
      ],
      "meta": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backups` | array<object> | Backup rows returned by Helpjuice. |
| `meta` | object | Pagination metadata for the backups collection. |

## Native endpoint

Through the native Helpjuice API, this operation is `GET /backups` (base URL `{{credentials.baseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-backups.md) for the provider-specific parameters and requirements.

