# CDC Content Services: List Media Types

Retrieves media types from CDC Content Services.

```
POST https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-media-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CDC Content Services `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-media-types/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cDCContentServices/actions/list-media-types/run', {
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
      "description": "string",
      "displayOrdinal": 1,
      "mediaCount": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Media type description. |
| `displayOrdinal` | number | Display order. |
| `mediaCount` | number | Number of media items for this media type. |
| `name` | string | Media type name. |

## Native endpoint

Through the native CDC Content Services API, this operation is `GET /v2/resources/mediatypes` (base URL `https://tools.cdc.gov/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-media-types.md) for the provider-specific parameters and requirements.

