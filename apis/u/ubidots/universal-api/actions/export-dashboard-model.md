# Ubidots: Export Dashboard Model



```
POST https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/export-dashboard-model/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ubidots `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/export-dashboard-model/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dashboardKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ubidots/actions/export-dashboard-model/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dashboardKey": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dashboardKey` | string | yes | The dashboard ID or key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dashboard": {},
      "id": "string",
      "label": "string",
      "name": "Ava Chen",
      "settings": {},
      "variables": [
        {}
      ],
      "widgets": [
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
| `dashboard` | object |  |
| `id` | string |  |
| `label` | string |  |
| `name` | string |  |
| `settings` | object |  |
| `variables` | array<object> |  |
| `widgets` | array<object> |  |

## Native endpoint

Through the native Ubidots API, this operation is `GET /dashboards/:dashboard_key/_/export_models` (base URL `https://industrial.api.ubidots.com/api/v2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/export-dashboard-model.md) for the provider-specific parameters and requirements.

