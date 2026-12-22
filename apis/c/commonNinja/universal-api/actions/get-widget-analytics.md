# Common Ninja: Get Widget Analytics

Retrieves widget analytics from Common Ninja.

```
POST https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-analytics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Common Ninja `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-analytics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/commonNinja/actions/get-widget-analytics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `breakdown` | string | no | Analytics breakdown value. |
| `endDate` | string | no | End date for the analytics period. |
| `events` | string | no | Comma-separated analytics events to include. |
| `id` | string | yes | The widget ID. |
| `startDate` | string | no | Start date for the analytics period. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dates": [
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
| `dates` | array<object> |  |

## Native endpoint

Through the native Common Ninja API, this operation is `GET /widgets/:id/analytics` (base URL `https://api.commoninja.com/platform/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-widget-analytics.md) for the provider-specific parameters and requirements.

