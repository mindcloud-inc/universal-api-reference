# Buy Me a Coffee: List Members

Retrieves members from Buy Me a Coffee.

```
POST https://connect.mindcloud.co/v2/universal/apps/buyMeACoffee/actions/list-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Buy Me a Coffee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buyMeACoffee/actions/list-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "status": "all"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buyMeACoffee/actions/list-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "status": "all"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `status` | string | yes | Filter memberships by status. Official docs allow active, inactive, or all. Default: `all`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentPage": 1,
      "data": [
        {
          "country": "string",
          "messageVisibility": 1,
          "payerEmail": "ava@example.com",
          "payerName": "Ava Chen",
          "referer": "string",
          "subscriptionCancelledOn": "2026-05-07T12:00:00.000Z",
          "subscriptionCoffeeNum": 1,
          "subscriptionCoffeePrice": "string",
          "subscriptionCreatedOn": "2026-05-07T12:00:00.000Z",
          "subscriptionCurrency": "string",
          "subscriptionCurrentPeriodEnd": "2026-05-07T12:00:00.000Z",
          "subscriptionCurrentPeriodStart": "2026-05-07T12:00:00.000Z",
          "subscriptionDurationType": "string",
          "subscriptionId": 1,
          "subscriptionIsCancelled": true,
          "subscriptionIsCancelledAtPeriodEnd": true,
          "subscriptionMessage": "string",
          "subscriptionUpdatedOn": "2026-05-07T12:00:00.000Z",
          "transactionId": "string"
        }
      ],
      "firstPageUrl": "https://example.com",
      "from": 1,
      "lastPage": 1,
      "lastPageUrl": "https://example.com",
      "nextPageUrl": "https://example.com",
      "path": "string",
      "perPage": 1,
      "prevPageUrl": "https://example.com",
      "to": 1,
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPage` | number |  |
| `data` | array<object> |  |
| `data[].country` | string |  |
| `data[].messageVisibility` | number |  |
| `data[].payerEmail` | string |  |
| `data[].payerName` | string |  |
| `data[].referer` | string |  |
| `data[].subscriptionCancelledOn` | date |  |
| `data[].subscriptionCoffeeNum` | number |  |
| `data[].subscriptionCoffeePrice` | string |  |
| `data[].subscriptionCreatedOn` | date |  |
| `data[].subscriptionCurrency` | string |  |
| `data[].subscriptionCurrentPeriodEnd` | date |  |
| `data[].subscriptionCurrentPeriodStart` | date |  |
| `data[].subscriptionDurationType` | string |  |
| `data[].subscriptionId` | number |  |
| `data[].subscriptionIsCancelled` | boolean |  |
| `data[].subscriptionIsCancelledAtPeriodEnd` | boolean |  |
| `data[].subscriptionMessage` | string |  |
| `data[].subscriptionUpdatedOn` | date |  |
| `data[].transactionId` | string |  |
| `firstPageUrl` | string |  |
| `from` | number |  |
| `lastPage` | number |  |
| `lastPageUrl` | string |  |
| `nextPageUrl` | string |  |
| `path` | string |  |
| `perPage` | number |  |
| `prevPageUrl` | string |  |
| `to` | number |  |
| `total` | number |  |

## Native endpoint

Through the native Buy Me a Coffee API, this operation is `GET /subscriptions` (base URL `https://developers.buymeacoffee.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-members.md) for the provider-specific parameters and requirements.

