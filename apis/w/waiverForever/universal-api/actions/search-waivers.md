# WaiverForever: Search Waivers

Finds waivers in WaiverForever by search criteria.

```
POST https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/search-waivers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WaiverForever `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/search-waivers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/waiverForever/actions/search-waivers/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endTimestamp` | number | no | End timestamp in seconds. |
| `page` | number | no | Results page number. |
| `perPage` | number | no | Results returned per page. |
| `searchTerm` | string | no | Search keyword. |
| `startTimestamp` | number | no | Start timestamp in seconds. |
| `templateIds` | list<string> | no | Template ids to constrain the search. Accepts multiple values as an array. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "page": 1,
      "perPage": 1,
      "total": 1,
      "waivers": [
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
| `page` | number | Current search results page. |
| `perPage` | number | Number of waivers returned per page. |
| `total` | number | Total waivers matching the search. |
| `waivers` | array<object> | Waivers matching the search filters. |

## Native endpoint

Through the native WaiverForever API, this operation is `POST /openapi/v1/waiver/search` (base URL `https://api.waiverforever.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-waivers.md) for the provider-specific parameters and requirements.

