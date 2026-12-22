# Statsig: Replace Widgets on Dashboard

Replaces widgets on dashboard in Statsig.

```
POST https://connect.mindcloud.co/v2/universal/apps/statsig/actions/replace-widgets-on-dashboard-put-console-v1-dashboards-id-widgets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Statsig `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statsig/actions/replace-widgets-on-dashboard-put-console-v1-dashboards-id-widgets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "widgets": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statsig/actions/replace-widgets-on-dashboard-put-console-v1-dashboards-id-widgets/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "widgets": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | id |
| `widgets` | list | yes | Request body field. |
| `defaults` | object | no | Request body field. |
| `maxCols` | number | no | Request body field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {},
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Statsig response data payload. |
| `message` | string | Statsig response message. |

## Native endpoint

Through the native Statsig API, this operation is `PUT /console/v1/dashboards/{id}/widgets` (base URL `https://statsigapi.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/replace-widgets-on-dashboard-put-console-v1-dashboards-id-widgets.md) for the provider-specific parameters and requirements.

