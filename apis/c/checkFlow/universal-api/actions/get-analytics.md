# CheckFlow: Get Analytics



```
POST https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/get-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CheckFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/get-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "periodStartDate": "2026-03-20"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/get-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "periodStartDate": "2026-03-20"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `periodStartDate` | string | yes | The start of the reporting period in YYYY-MM-DD format. Example: `2026-03-20`. |
| `periodEndDate` | string | no | The end of the reporting period in YYYY-MM-DD format. If omitted, today is used. Example: `2026-03-27`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "checklists": [
        {}
      ],
      "tasks": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `checklists` | array<object> | Checklist analytics rows for the requested period. |
| `tasks` | array<object> | Task analytics rows for the requested period. |

## Native endpoint

Through the native CheckFlow API, this operation is `GET /api/analytics/all` (base URL `https://app.checkflow.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-analytics.md) for the provider-specific parameters and requirements.

