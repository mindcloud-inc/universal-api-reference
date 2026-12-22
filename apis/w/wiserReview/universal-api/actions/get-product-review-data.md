# WiserReview: Get Product Review Data

Retrieves product review data from WiserReview.

```
POST https://connect.mindcloud.co/v2/universal/apps/wiserReview/actions/get-product-review-data/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WiserReview `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wiserReview/actions/get-product-review-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wiserReview/actions/get-product-review-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | Product ID for which to retrieve review data. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "arrimg": [
        "string"
      ],
      "arrvdo": [
        "string"
      ],
      "cn": "string",
      "createdAt": "string",
      "ct": "string",
      "Id": "string",
      "ircmnd": true,
      "ivrfd": true,
      "pid": "string",
      "pn": "string",
      "rtng": 1,
      "rttl": "string",
      "rtxt": "string",
      "st": "string",
      "udt": "string",
      "un": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `arrimg` | array<string> | Review image URLs. |
| `arrvdo` | array<string> | Review video URLs. |
| `cn` | string | Reviewer country. |
| `createdAt` | string | Record creation timestamp. |
| `ct` | string | Reviewer city. |
| `Id` | string | Unique review identifier. |
| `ircmnd` | boolean | Whether the reviewer recommends the product. |
| `ivrfd` | boolean | Whether the review is verified. |
| `pid` | string | Product identifier associated with the review. |
| `pn` | string | Product name. |
| `rtng` | number | Rating value. |
| `rttl` | string | Review title. |
| `rtxt` | string | Review text content. |
| `st` | string | Reviewer state or region. |
| `udt` | string | Last update timestamp. |
| `un` | string | Reviewer display name. |

## Native endpoint

Through the native WiserReview API, this operation is `POST https://rs.wiserreview.com/api/v1/getProductReviewData` (base URL `https://api.wiserreview.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-review-data.md) for the provider-specific parameters and requirements.

