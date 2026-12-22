# Lunch Money: Get budget summary



```
POST https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-budget-summary/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lunch Money `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-budget-summary/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "start_date": "string",
    "end_date": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-budget-summary/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "start_date": "string",
      "end_date": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `start_date` | string | yes | Inclusive start date (YYYY-MM-DD). |
| `end_date` | string | yes | Inclusive end date (YYYY-MM-DD). |
| `include_totals` | boolean | no |  |
| `include_occurrences` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryId": 1,
      "occurrences": [
        {}
      ],
      "totals": {
        "otherActivity": 1,
        "recurringActivity": 1,
        "recurringExpected": 1,
        "recurringRemaining": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryId` | number |  |
| `occurrences` | array<object> |  |
| `totals` | object |  |
| `totals.otherActivity` | number |  |
| `totals.recurringActivity` | number |  |
| `totals.recurringExpected` | number |  |
| `totals.recurringRemaining` | number |  |

## Native endpoint

Through the native Lunch Money API, this operation is `GET /summary` (base URL `https://api.lunchmoney.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-budget-summary.md) for the provider-specific parameters and requirements.

