# City of Tampa, Florida: Get Collection Item

Retrieves a collection item from City of Tampa, Florida.

```
POST https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/get-collection-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a City of Tampa, Florida `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/get-collection-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string",
    "itemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/get-collection-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string",
      "itemId": "string"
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
| `itemId` | string | yes | GeoHub item identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "geometry": {},
      "id": "string",
      "links": [
        {}
      ],
      "properties": {},
      "time": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `geometry` | object |  |
| `id` | string |  |
| `links` | array<object> |  |
| `properties` | object |  |
| `time` | string |  |
| `type` | string |  |

## Native endpoint

Through the native City of Tampa, Florida API, this operation is `GET https://city-tampa.opendata.arcgis.com/api/search/v1/collections/:collectionId/items/:itemId` (base URL `https://www.tampa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-collection-item.md) for the provider-specific parameters and requirements.

