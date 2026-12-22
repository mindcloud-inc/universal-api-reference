# Seven: Get Statistics

Retrieves account statistics from Seven.

```
POST https://connect.mindcloud.co/v2/universal/apps/seven/actions/get-statistics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seven `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seven/actions/get-statistics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seven/actions/get-statistics/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start` | date | no | Start date of the statistics in the format YYYY-MM-DD. The date from 30 days ago is set by default. |
| `end` | date | no | End date of the statistics. The current day by default. |
| `label` | string | no | Only shows data for a specific label. |
| `subaccounts` | number | no | Receive data only for the main account, for all your (sub)accounts or only for specific subaccounts ID of a subaccount - Displays the data of a specific subaccount. all - Displays the data of all accounts and subaccounts cumulatively. only_main - Displays only the data of the main account. |
| `groupBy` | date | no | Defines the grouping of the data. The default value is date . |

## Response

```json
{
  "success": true,
  "data": [
    {
      "date": "2026-05-07T12:00:00.000Z",
      "hlr": 1,
      "inbound": 1,
      "mnp": 1,
      "rcs": 1,
      "sms": 1,
      "usage_eur": 1,
      "voice": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `date` | date |  |
| `hlr` | number |  |
| `inbound` | number |  |
| `mnp` | number |  |
| `rcs` | number |  |
| `sms` | number |  |
| `usage_eur` | number |  |
| `voice` | number |  |

## Native endpoint

Through the native Seven API, this operation is `GET /analytics` (base URL `https://gateway.seven.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-statistics.md) for the provider-specific parameters and requirements.

