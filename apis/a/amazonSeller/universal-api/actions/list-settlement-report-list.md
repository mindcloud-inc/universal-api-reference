# Amazon Seller: List Settlement Report List

Retrieves Settlement reports from Amazon Seller.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/list-settlement-report-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazon Seller `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/list-settlement-report-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/list-settlement-report-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reportType` | list | no | One of: `GET_V2_SETTLEMENT_REPORT_DATA_FLAT_FILE_V2`. |
| `processingStatuses` | list | no | One of: `CANCELLED`, `DONE`, `FATAL`, `IN_PROGRESS`, `IN_QUEUE`. Accepts multiple values as an array. |
| `createdSince` | string | no |  |
| `createdUntil` | string | no |  |
| `marketplaces` | list | no | One of: `A1AM78C64UM0Y8`, `A2EUQ1WTGCTBG2`, `ATVPDKIKX0DER`. Accepts multiple values as an array. |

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
| `marketplaceIds` | array<string> |  |
| `processingEndTime` | string |  |
| `processingStartTime` | string |  |
| `processingStatus` | string |  |
| `reportDocumentId` | string |  |
| `reportId` | string |  |
| `reportType` | string |  |

## Native endpoint

Through the native Amazon Seller API, this operation is `GET reports/2021-06-30/reports` (base URL `https://{{credentials.environment}}-{{credentials.region}}.amazon.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-settlement-report-list.md) for the provider-specific parameters and requirements.

