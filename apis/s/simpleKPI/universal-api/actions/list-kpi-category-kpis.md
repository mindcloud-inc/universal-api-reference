# SimpleKPI: List KPI Category KPIs

Retrieves KPIs from a SimpleKPI KPI category.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/list-kpi-category-kpis/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimpleKPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/list-kpi-category-kpis/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "categoryId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/list-kpi-category-kpis/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "categoryId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `categoryId` | number | yes | SimpleKPI KPI category ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aggregate_function": "string",
      "category_id": 1,
      "created_at": "string",
      "description": "string",
      "frequency_id": "string",
      "icon_id": 1,
      "id": 1,
      "is_active": true,
      "is_calculated": true,
      "name": "Ava Chen",
      "sort_order": 1,
      "target_default": "string",
      "unit_id": 1,
      "updated_at": "string",
      "value_direction": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aggregate_function` | string |  |
| `category_id` | number |  |
| `created_at` | string |  |
| `description` | string |  |
| `frequency_id` | string |  |
| `icon_id` | number |  |
| `id` | number |  |
| `is_active` | boolean |  |
| `is_calculated` | boolean |  |
| `name` | string |  |
| `sort_order` | number |  |
| `target_default` | string |  |
| `unit_id` | number |  |
| `updated_at` | string |  |
| `value_direction` | string |  |

## Native endpoint

Through the native SimpleKPI API, this operation is `GET kpicategories/:categoryId/kpis` (base URL `https://{{credentials.subdomain}}.simplekpi.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-kpi-category-kpis.md) for the provider-specific parameters and requirements.

