# City of Tampa, Florida: List Connected Records

Retrieves connected records from City of Tampa, Florida.

```
POST https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-connected-records/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a City of Tampa, Florida `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-connected-records/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionId": "string",
    "recordId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cityOfTampaFlorida/actions/list-connected-records/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionId": "string",
      "recordId": "string"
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
| `recordId` | string | yes | GeoHub record identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "features": [
        "string"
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
| `features` | array<string> |  |
| `links` | array<object> |  |
| `numberMatched` | number |  |
| `numberReturned` | number |  |
| `timestamp` | string |  |
| `type` | string |  |

## Native endpoint

Through the native City of Tampa, Florida API, this operation is `GET https://city-tampa.opendata.arcgis.com/api/search/v1/collections/:collectionId/items/:recordId/connected` (base URL `https://www.tampa.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-connected-records.md) for the provider-specific parameters and requirements.

