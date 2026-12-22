# Walmart: Get Feed Item Status

Returns the overall feed status and item-level ingestion details for the specified feed.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-feed-item-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-feed-item-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feedId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-feed-item-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feedId": "string"
    },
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
| `includeDetails` | boolean | no | When true, includes detailed ingestion records for each item in the feed. Example: `False`. |
| `feedId` | string | yes | A unique ID returned from the Bulk Upload API, used for tracking the feed file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "channelType": "string",
      "createdBy": "string",
      "feedId": "string",
      "feedStatus": "string",
      "feedSubmissionDate": "2026-05-07T12:00:00.000Z",
      "itemDetails": {
        "itemIngestionStatus": [
          {
            "index": 1,
            "ingestionStatus": "string",
            "itemid": "string",
            "martId": 1,
            "sku": "string"
          }
        ]
      },
      "itemsFailed": 1,
      "itemsProcessing": 1,
      "itemsReceived": 1,
      "itemsSucceeded": 1,
      "limit": 1,
      "offset": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `channelType` | string |  |
| `createdBy` | string |  |
| `feedId` | string |  |
| `feedStatus` | string |  |
| `feedSubmissionDate` | date |  |
| `itemDetails.itemIngestionStatus[].index` | number |  |
| `itemDetails.itemIngestionStatus[].ingestionStatus` | string |  |
| `itemDetails.itemIngestionStatus[].itemid` | string |  |
| `itemDetails.itemIngestionStatus[].martId` | number |  |
| `itemDetails.itemIngestionStatus[].sku` | string |  |
| `itemsFailed` | number |  |
| `itemsProcessing` | number |  |
| `itemsReceived` | number |  |
| `itemsSucceeded` | number |  |
| `limit` | number |  |
| `offset` | number |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/feeds/:feedId` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-feed-item-status.md) for the provider-specific parameters and requirements.

