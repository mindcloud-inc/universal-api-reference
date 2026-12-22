# GrowthBook: Update a single dashboard

Updates an existing dashboard in GrowthBook.

```
POST https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-dashboard/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GrowthBook `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-dashboard/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "prj_19g6smo332up7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/growthBook/actions/update-dashboard/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "prj_19g6smo332up7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Default: `prj_19g6smo332up7`. |
| `title` | string | no | The display name of the Dashboard |
| `editLevel` | string | no | Dashboards that are "published" are editable by organization members with appropriate permissions |
| `shareLevel` | string | no | General Dashboards only. Dashboards that are "published" are viewable by organization members with appropriate permissions |
| `enableAutoUpdates` | boolean | no | If enabled for a General Dashboard, also requires an updateSchedule |
| `updateSchedule` | object | no |  |
| `projects` | list<string> | no | General Dashboards only, Experiment Dashboards use the experiment's projects |
| `blocks[]` | array<object> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dashboard": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dashboard` | object |  |

## Native endpoint

Through the native GrowthBook API, this operation is `PUT /dashboards/:id` (base URL `https://api.growthbook.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-dashboard.md) for the provider-specific parameters and requirements.

