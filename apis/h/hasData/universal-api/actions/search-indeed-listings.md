# HasData: Search Indeed Listings

Retrieves Indeed listings from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-indeed-listings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-indeed-listings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "keyword": "string",
    "location": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-indeed-listings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "keyword": "string",
      "location": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | no | Indeed domain, such as www.indeed.com. |
| `keyword` | string | yes | Job keyword to search on Indeed. |
| `location` | string | yes | Location to search on Indeed. |
| `sort` | string | no | Sort order for Indeed results, such as date. |
| `start` | number | no | Result offset for Indeed pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobs": [
        {}
      ],
      "pagination": {},
      "requestMetadata": {},
      "searchInformation": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobs` | array<object> |  |
| `pagination` | object |  |
| `requestMetadata` | object |  |
| `searchInformation` | object |  |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/indeed/listing` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-indeed-listings.md) for the provider-specific parameters and requirements.

