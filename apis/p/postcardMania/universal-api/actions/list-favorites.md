# PostcardMania: List Favorites

Retrieves favorite designs from PostcardMania.

```
POST https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/list-favorites/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PostcardMania `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/list-favorites/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/postcardMania/actions/list-favorites/run', {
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
      "createdDateTime": "2026-05-07T12:00:00.000Z",
      "designID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdDateTime` | date | Timestamp when the design was favorited. |
| `designID` | number | Favorited design identifier. |

## Native endpoint

Through the native PostcardMania API, this operation is `GET /gallery/favorites` (base URL `https://v3.pcmintegrations.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-favorites.md) for the provider-specific parameters and requirements.

