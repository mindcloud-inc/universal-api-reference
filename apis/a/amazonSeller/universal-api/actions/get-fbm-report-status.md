# Amazon Seller: Get FBM Report Status

Retrieves FBM report details from Amazon Seller.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-fbm-report-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazon Seller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-fbm-report-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reportId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-fbm-report-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reportId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reportId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdTime": "string",
      "dataEndTime": "string",
      "dataStartTime": "string",
      "marketplaceIds": [
        "string"
      ],
      "processingEndTime": "string",
      "processingStartTime": "string",
      "processingStatus": "string",
      "reportDocumentId": "string",
      "reportId": "string",
      "reportType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdTime` | string |  |
| `dataEndTime` | string |  |
| `dataStartTime` | string |  |
| `marketplaceIds[]` | string |  |
| `processingEndTime` | string |  |
| `processingStartTime` | string |  |
| `processingStatus` | string |  |
| `reportDocumentId` | string |  |
| `reportId` | string |  |
| `reportType` | string |  |

## Native endpoint

Through the native Amazon Seller API, this operation is `GET reports/2021-06-30/reports/:reportId` (base URL `https://{{credentials.environment}}-{{credentials.region}}.amazon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-fbm-report-status.md) for the provider-specific parameters and requirements.

