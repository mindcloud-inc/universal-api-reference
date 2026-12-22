# Lunch Money: Get budget settings



```
POST https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-budget-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lunch Money `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-budget-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-budget-settings/run', {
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
      "budgetHideNoActivity": true,
      "budgetIncomeOption": "string",
      "budgetPeriodAnchorDate": "2026-05-07T12:00:00.000Z",
      "budgetPeriodGranularity": "string",
      "budgetPeriodQuantity": 1,
      "budgetRolloverLeftToBudget": true,
      "budgetUseLastDayOfMonth": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `budgetHideNoActivity` | boolean |  |
| `budgetIncomeOption` | string |  |
| `budgetPeriodAnchorDate` | date |  |
| `budgetPeriodGranularity` | string |  |
| `budgetPeriodQuantity` | number |  |
| `budgetRolloverLeftToBudget` | boolean |  |
| `budgetUseLastDayOfMonth` | boolean |  |

## Native endpoint

Through the native Lunch Money API, this operation is `GET /budgets/settings` (base URL `https://api.lunchmoney.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-budget-settings.md) for the provider-specific parameters and requirements.

