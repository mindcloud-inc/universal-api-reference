# RoboAuditor: Get Report Settings



```
POST https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/get-report-settings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RoboAuditor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/get-report-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/roboAuditor/actions/get-report-settings/run', {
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
| `domainId` | string | no | Domain identifier for report settings. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "report_manager_settings": {},
      "user_recommendations": {},
      "user_short_recommendations": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `report_manager_settings` | object |  |
| `user_recommendations` | object |  |
| `user_short_recommendations` | object |  |

## Native endpoint

Through the native RoboAuditor API, this operation is `GET /settings/report` (base URL `https://app.siteauditor.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-report-settings.md) for the provider-specific parameters and requirements.

