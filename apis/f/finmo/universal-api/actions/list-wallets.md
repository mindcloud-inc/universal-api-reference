# Finmo: List Wallets

Retrieves wallets from the Finmo platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/finmo/actions/list-wallets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finmo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finmo/actions/list-wallets/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finmo/actions/list-wallets/run', {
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
| `category` | string | no | Filter wallets by category. |
| `createdAt` | string | no | Filter by UTC creation date (YYYY-MM-DD). |
| `startTime` | number | no | Filter from epoch start timestamp. |
| `endTime` | number | no | Filter to epoch end timestamp. |
| `limit` | number | no | Maximum number of records per page. |
| `page` | number | no | Page number to return. |
| `customerId` | string | no | Filter wallets for a specific customer. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        [
          {}
        ]
      ],
      "requestId": "string",
      "requestTime": "string",
      "statusCode": 1,
      "statusText": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[]` | array<object> |  |
| `data[].category` | string |  |
| `data[].createdAt` | string |  |
| `data[].customerId` | object |  |
| `data[].deletedAt` | object |  |
| `data[].description` | string |  |
| `data[].isActive` | boolean |  |
| `data[].isDeleted` | boolean |  |
| `data[].metadata` | object |  |
| `data[].orgId` | string |  |
| `data[].scope` | string |  |
| `data[].updatedAt` | string |  |
| `data[].walletAlias` | string |  |
| `data[].walletId` | string |  |
| `data[].webhookUrl` | object |  |
| `requestId` | string |  |
| `requestTime` | string |  |
| `statusCode` | number |  |
| `statusText` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native Finmo API, this operation is `GET /wallet` (base URL `https://api.finmo.net/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-wallets.md) for the provider-specific parameters and requirements.

