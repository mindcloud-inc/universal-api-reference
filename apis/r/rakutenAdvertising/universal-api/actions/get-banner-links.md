# Rakuten Advertising: Get banner links

Retrieves banner links from Rakuten Advertising.

```
POST https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-banner-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rakuten Advertising `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-banner-links/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "advertiserId": "string",
    "bannerSizeCode": "string",
    "campaignId": "0",
    "categoryId": "string",
    "linkEndDate": "https://example.com",
    "linkStartDate": "https://example.com",
    "page": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/get-banner-links/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "advertiserId": "string",
      "bannerSizeCode": "string",
      "campaignId": "0",
      "categoryId": "string",
      "linkEndDate": "https://example.com",
      "linkStartDate": "https://example.com",
      "page": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `advertiserId` | string | yes | Rakuten advertiser ID. |
| `bannerSizeCode` | string | yes | Rakuten banner size code. |
| `campaignId` | string | yes | Deprecated Rakuten campaign ID path slot; use 0 when no value is required. Default: `0`. |
| `categoryId` | string | yes | Creative category ID. |
| `linkEndDate` | string | yes | End date for link availability in the format expected by Rakuten Link Locator. |
| `linkStartDate` | string | yes | Start date for link availability in the format expected by Rakuten Link Locator. |
| `page` | number | yes | Page number. Default: `1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "advertiserId": "string",
      "advertiserName": "Ava Chen",
      "categoryId": "string",
      "endDate": "2026-05-07T12:00:00.000Z",
      "imageUrl": "https://example.com",
      "linkId": "https://example.com",
      "name": "Ava Chen",
      "rawXml": "string",
      "startDate": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `advertiserId` | string |  |
| `advertiserName` | string |  |
| `categoryId` | string |  |
| `endDate` | date |  |
| `imageUrl` | string |  |
| `linkId` | string |  |
| `name` | string |  |
| `rawXml` | string |  |
| `startDate` | date |  |
| `url` | string |  |

## Native endpoint

Through the native Rakuten Advertising API, this operation is `GET /linklocator/1.0/getBannerLinks/{advertiserId}/{categoryId}/{linkStartDate}/{linkEndDate}/{bannerSizeCode}/{campaignId}/{page}` (base URL `https://api.linksynergy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-banner-links.md) for the provider-specific parameters and requirements.

