# Tidely: Create Daily Plan



```
POST https://connect.mindcloud.co/v2/universal/apps/tidely/actions/create-daily-plan/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tidely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tidely/actions/create-daily-plan/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tidely/actions/create-daily-plan/run', {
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
| `amount` | string | no | Plan amount. |
| `categoryId` | string | no | Tidely category ID. |
| `date` | string | no | Plan date in YYYY-MM-DD format. |
| `name` | string | no | Name of the Tidely plan. |
| `period` | string | no | Plan period: DAILY. |
| `replaceCurrentValuesForThePeriod` | string | no | Whether to replace existing values for the same period. |
| `scenarioId` | string | no | Tidely scenario ID. |
| `type` | string | no | Plan type. Use ONE_TIME. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the plan creation operation succeeded. |

## Native endpoint

Through the native Tidely API, this operation is `POST /api/v1/open-api/plans` (base URL `https://api.tidely.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-daily-plan.md) for the provider-specific parameters and requirements.

