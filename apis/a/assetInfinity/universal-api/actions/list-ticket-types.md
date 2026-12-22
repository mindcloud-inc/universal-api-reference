# Asset Infinity: List Ticket Types

Retrieves ticket types from Asset Infinity.

```
POST https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-ticket-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Asset Infinity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-ticket-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/assetInfinity/actions/list-ticket-types/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "isOTPRequired": 1,
          "parentTicketTypeId": "string",
          "rowIndexNumber": 1,
          "ticketType": "string",
          "ticketTypeid": 1
        }
      ],
      "isSuccess": true,
      "message": "string",
      "statusCode": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].isOTPRequired` | number |  |
| `data[].parentTicketTypeId` | string |  |
| `data[].rowIndexNumber` | number |  |
| `data[].ticketType` | string |  |
| `data[].ticketTypeid` | number |  |
| `isSuccess` | boolean |  |
| `message` | string |  |
| `statusCode` | number |  |

## Native endpoint

Through the native Asset Infinity API, this operation is `GET TicketTypeList` (base URL `https://api.assetinfinity.io/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ticket-types.md) for the provider-specific parameters and requirements.

