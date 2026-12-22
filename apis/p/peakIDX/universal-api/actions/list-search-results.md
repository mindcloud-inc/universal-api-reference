# PeakIDX: List Search Results

Retrieves listings for a saved search in PeakIDX.

```
POST https://connect.mindcloud.co/v2/universal/apps/peakIDX/actions/list-search-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PeakIDX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peakIDX/actions/list-search-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchEmbedId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peakIDX/actions/list-search-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchEmbedId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchEmbedId` | string | yes | The saved search embed identifier from the PeakIDX Search Embeds page. |
| `offset` | number | no | Starting position for the results. PeakIDX docs allow values from 0 through 10000. Default: `0`. |
| `limit` | number | no | Maximum number of results to return. PeakIDX docs allow values from 0 through 200. Default: `10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "listings": [
        [
          {}
        ]
      ],
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Number of listings returned in this response. |
| `listings[]` | array<object> | Listings returned for the requested saved search. |
| `listings[].address` | string | Listing street address. |
| `listings[].baths` | number | Bathroom count. |
| `listings[].beds` | number | Bedroom count. |
| `listings[].city` | string | Listing city. |
| `listings[].listingId` | number | PeakIDX listing identifier. |
| `listings[].price` | number | Listing price. |
| `total` | number | Total number of listings that match the saved search. |

## Native endpoint

Through the native PeakIDX API, this operation is `GET https://{{credentials.siteName}}.peakidxsites.com/search-results-api/:searchEmbedId` (base URL `https://account.peakidxsites.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-search-results.md) for the provider-specific parameters and requirements.

