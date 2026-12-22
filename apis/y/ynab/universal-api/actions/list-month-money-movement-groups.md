# YNAB: List Month Money Movement Groups

Retrieves money movement groups for a month in YNAB.

```
POST https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-month-money-movement-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a YNAB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-month-money-movement-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "planId": "string",
    "month": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ynab/actions/list-month-money-movement-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "planId": "string",
      "month": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `planId` | string | yes | The id of the plan. You can also use last-used or default when enabled. |
| `month` | string | yes | The plan month in YYYY-MM-DD format or current. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "groupCreatedAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "month": "2026-05-07T12:00:00.000Z",
      "note": "string",
      "performedByUserId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `groupCreatedAt` | date | When the money movement group was created. |
| `id` | string | The money movement group ID. |
| `month` | date | The month of the money movement group. |
| `note` | string | The money movement group note, when present. |
| `performedByUserId` | string | The user who performed the money movement group, when present. |

## Native endpoint

Through the native YNAB API, this operation is `GET /plans/:planId/months/:month/money_movement_groups` (base URL `https://api.ynab.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-month-money-movement-groups.md) for the provider-specific parameters and requirements.

