# Soniox: Get transcriptions

Retrieves transcriptions from Soniox.

```
POST https://connect.mindcloud.co/v2/universal/apps/soniox/actions/get-transcriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Soniox `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/soniox/actions/get-transcriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/soniox/actions/get-transcriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "nextPageCursor": "string",
      "transcriptions": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nextPageCursor` | string | Cursor for the next page of results. |
| `transcriptions` | array<object> | Transcriptions in the Soniox account. |

## Native endpoint

Through the native Soniox API, this operation is `GET /transcriptions` (base URL `https://api.soniox.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-transcriptions.md) for the provider-specific parameters and requirements.

