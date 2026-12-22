# City of Tampa, Florida: List Collection Items

Retrieves collection items from City of Tampa, Florida.

```
POST https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-collection-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a City of Tampa, Florida `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-collection-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-collection-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionId` | string | yes | Search API collection identifier, for example dataset. |
| `limit` | number | no | Maximum number of rows to return. |
| `offset` | number | no | Zero-based offset for paging through collection items. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "features": [
        {}
      ],
      "links": [
        {}
      ],
      "numberMatched": 1,
      "numberReturned": 1,
      "timestamp": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `features` | array<object> |  |
| `links` | array<object> |  |
| `numberMatched` | number |  |
| `numberReturned` | number |  |
| `timestamp` | string |  |
| `type` | string |  |

## Native endpoint

Through the native City of Tampa, Florida API, this operation is `GET https://city-tampa.opendata.arcgis.com/api/search/v1/collections/:collectionId/items` (base URL `https://www.tampa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-collection-items.md) for the provider-specific parameters and requirements.

