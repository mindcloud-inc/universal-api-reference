# Grafana: Get Dashboard By UID

Retrieves a dashboard from Grafana by UID.

```
POST https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-dashboard-by-uid/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grafana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-dashboard-by-uid/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grafana/actions/get-dashboard-by-uid/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uid` | string | yes | The dashboard UID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dashboard": {
        "id": 1,
        "title": "string",
        "uid": "string",
        "version": 1
      },
      "meta": {
        "folderTitle": "string",
        "folderUid": "string",
        "slug": "string",
        "url": "https://example.com",
        "version": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dashboard.id` | number |  |
| `dashboard.title` | string |  |
| `dashboard.uid` | string |  |
| `dashboard.version` | number |  |
| `meta.folderTitle` | string |  |
| `meta.folderUid` | string |  |
| `meta.slug` | string |  |
| `meta.url` | string |  |
| `meta.version` | number |  |

## Native endpoint

Through the native Grafana API, this operation is `GET /dashboards/uid/:uid` (base URL `https://apps78aa.grafana.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-dashboard-by-uid.md) for the provider-specific parameters and requirements.

