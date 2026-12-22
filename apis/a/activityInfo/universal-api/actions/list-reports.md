# ActivityInfo: List Reports

Retrieves available reports from your ActivityInfo account.

```
POST https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ActivityInfo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-reports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/activityInfo/actions/list-reports/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "icon": "string",
      "id": "string",
      "label": "string",
      "lastUpdateTime": 1,
      "owned": true,
      "published": true,
      "shared": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `icon` | string | Report display icon. |
| `id` | string | Report ID. |
| `label` | string | Report title. |
| `lastUpdateTime` | number | Last report definition update time. |
| `owned` | boolean | Whether the authenticated user owns the report. |
| `published` | boolean | Whether the report has been published. |
| `shared` | boolean | Whether the report is shared. |

## Native endpoint

Through the native ActivityInfo API, this operation is `GET /resources/reports` (base URL `https://www.activityinfo.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-reports.md) for the provider-specific parameters and requirements.

