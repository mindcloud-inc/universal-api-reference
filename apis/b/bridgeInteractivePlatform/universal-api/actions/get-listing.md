# Bridge Interactive Platform: Get listing

Retrieves a listing from Bridge Interactive Platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-listing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bridge Interactive Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-listing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dataset": "test",
    "listingId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgeInteractivePlatform/actions/get-listing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dataset": "test",
      "listingId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dataset` | string | yes | Bridge dataset code. This tenant was validated against dataset test. Default: `test`. |
| `listingId` | string | yes | Bridge listing identifier from the REST listings feed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ListingId": "string",
      "ListingKey": "string",
      "ListPrice": 1,
      "MlsStatus": "string",
      "ModificationTimestamp": "2026-05-07T12:00:00.000Z",
      "PropertyType": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ListingId` | string |  |
| `ListingKey` | string |  |
| `ListPrice` | number |  |
| `MlsStatus` | string |  |
| `ModificationTimestamp` | date |  |
| `PropertyType` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Bridge Interactive Platform API, this operation is `GET /:dataset/listings/:listingId` (base URL `https://api.bridgedataoutput.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-listing.md) for the provider-specific parameters and requirements.

