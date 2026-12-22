# Scrape do: Get Amazon offers

Retrieves Amazon offers with Scrape do.

```
POST https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-amazon-offers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Scrape do `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-amazon-offers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "asin": "string",
    "geocode": "string",
    "zipcode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scrapeDo/actions/get-amazon-offers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "asin": "string",
      "geocode": "string",
      "zipcode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `asin` | string | yes | The 10-character Amazon product identifier. |
| `geocode` | string | yes | Amazon marketplace country code such as us, gb, de, or jp. |
| `zipcode` | string | yes | Postal code formatted for the selected marketplace. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "asin": "string",
      "errorMessage": "string",
      "offers": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `asin` | string | Amazon product ASIN. |
| `errorMessage` | string | Error text when the request fails. |
| `offers` | array<object> | Seller offer entries. |
| `status` | string | Request status. |

## Native endpoint

Through the native Scrape do API, this operation is `GET /plugin/amazon/offer-listing` (base URL `https://api.scrape.do`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-amazon-offers.md) for the provider-specific parameters and requirements.

