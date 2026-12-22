# ActivityInfo: Get Database Billing Account

Retrieves a database's billing account from ActivityInfo.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-billing-account/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-billing-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "databaseId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/get-database-billing-account/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "databaseId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `databaseId` | string | yes | ActivityInfo database ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "databaseCount": 1,
      "id": 1,
      "name": "Ava Chen",
      "planName": "Ava Chen",
      "status": "string",
      "trial": true,
      "userCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string | Subscription code. |
| `databaseCount` | number | Current database count. |
| `id` | number | Billing account ID. |
| `name` | string | Billing account name. |
| `planName` | string | Plan name. |
| `status` | string | Billing account status. |
| `trial` | boolean | Whether this is a trial account. |
| `userCount` | number | Current unique invited user count. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/databases/:databaseId/billingAccount` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-database-billing-account.md) for the provider-specific parameters and requirements.

