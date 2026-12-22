# SquareSpace: Retrieve Basic Site Information

Retrieves basic site information from Squarespace.

```
POST https://connect.mindcloud.co/v2/universal/apps/squareSpace/actions/retrieve-basic-site-information/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SquareSpace `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/squareSpace/actions/retrieve-basic-site-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/squareSpace/actions/retrieve-basic-site-information/run', {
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
      "currency": "string",
      "id": "string",
      "language": "string",
      "location": {},
      "measurementStandard": "string",
      "siteId": "string",
      "timeZone": "string",
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string |  |
| `id` | string |  |
| `language` | string |  |
| `location` | object |  |
| `measurementStandard` | string |  |
| `siteId` | string |  |
| `timeZone` | string |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native SquareSpace API, this operation is `GET /1.0/authorization/website` (base URL `https://api.squarespace.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-basic-site-information.md) for the provider-specific parameters and requirements.

