# Datadog: List Dashboards

Retrieves dashboards from Datadog.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-dashboards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-dashboards/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-dashboards/run', {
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
| `filterShared` | boolean | no | Whether to return only shared dashboards. |
| `filterDeleted` | boolean | no | Whether to include deleted dashboards. |
| `count` | number | no | Maximum number of dashboards to return. |
| `start` | number | no | Starting offset for dashboard pagination. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dashboards": [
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
| `dashboards` | array<object> | Dashboards returned by the list request. |

## Native endpoint

Through the native Datadog API, this operation is `GET /api/v1/dashboard` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-dashboards.md) for the provider-specific parameters and requirements.

