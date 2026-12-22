# TgBooster: List Campaigns

Retrieves campaigns from a specific TgBooster cabinet.

```
POST https://connect.mindcloud.co/v2/universal/apps/tgBooster/actions/list-campaigns/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TgBooster `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tgBooster/actions/list-campaigns/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cabinetId": "242"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tgBooster/actions/list-campaigns/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cabinetId": "242"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cabinetId` | number | yes | Cabinet ID returned by List Cabinets. Example: `242`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filters[startDate]` | date | no | Start date for campaign statistics filtering. Example: `2023-03-01`. |
| `filters[finishDate]` | date | no | Finish date for campaign statistics filtering. Example: `2023-09-10`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ads_active_count": 1,
      "ads_count": 1,
      "ads_sum_budget": "string",
      "cabinet_id": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen",
      "stat_clicks": "string",
      "stat_joins": "string",
      "stat_spent": "string",
      "stat_views": "string",
      "status_id": 1,
      "status": {
        "id": 1,
        "indicator": "string",
        "name": "Ava Chen"
      },
      "system": 1,
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ads_active_count` | number | Active ad count. |
| `ads_count` | number | Total ad count. |
| `ads_sum_budget` | string | Sum of ad budgets as returned by TgBooster. |
| `cabinet_id` | number | Parent cabinet ID. |
| `created_at` | date | Campaign creation timestamp. |
| `id` | number | Campaign ID. |
| `name` | string | Campaign name. |
| `stat_clicks` | string | Campaign clicks statistic as returned by TgBooster. |
| `stat_joins` | string | Campaign joins statistic as returned by TgBooster. |
| `stat_spent` | string | Campaign spent statistic as returned by TgBooster. |
| `stat_views` | string | Campaign views statistic as returned by TgBooster. |
| `status_id` | number | Campaign status ID. |
| `status.id` | number | Nested status ID. |
| `status.indicator` | string | Nested status indicator. |
| `status.name` | string | Nested status label. |
| `system` | number | System campaign flag. |
| `updated_at` | date | Campaign update timestamp. |

## Native endpoint

Through the native TgBooster API, this operation is `POST /cabinet/{CabinetId}/companies` (base URL `https://api.tgbooster.ru/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaigns.md) for the provider-specific parameters and requirements.

