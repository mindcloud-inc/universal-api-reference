# HasData: Search Yelp Places

Retrieves Yelp place results from HasData.

```
POST https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-yelp-places/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HasData `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-yelp-places/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hasData/actions/search-yelp-places/run', {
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
| `domain` | string | no | Yelp domain, such as www.yelp.com. |
| `keyword` | string | yes | Search keyword for Yelp businesses. |
| `location` | string | yes | Location to search for Yelp businesses. |
| `start` | string | no | Result offset for Yelp pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ads": [
        {}
      ],
      "organicResults": [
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
| `ads` | array<object> |  |
| `organicResults` | array<object> |  |
| `pagination` | object |  |
| `requestMetadata` | object |  |
| `searchInformation` | object |  |

## Native endpoint

Through the native HasData API, this operation is `GET /scrape/yelp/search` (base URL `https://api.hasdata.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-yelp-places.md) for the provider-specific parameters and requirements.

