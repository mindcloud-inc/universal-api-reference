# Linkila: Get Access Log

Retrieves access log entries from Linkila.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkila/actions/get-access-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linkila `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkila/actions/get-access-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkila/actions/get-access-log/run', {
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
| `before` | date | no | Optional ISO date-time cursor; return access-log entries before this timestamp. |
| `limit` | number | no | Maximum number of access-log entries to return. Official maximum: 500. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | object | no | Optional Linkila analytics filter object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "pageInfo": {},
        "results": [
          {}
        ]
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Access-log response object. |
| `data.pageInfo` | object | Access-log pagination metadata including lastTs. |
| `data.results` | array<object> | Access log entries with timestamp, linkId, shortURLId, ip, ref_url, region, language, deviceType, os_name, browser_name. |

## Native endpoint

Through the native Linkila API, this operation is `POST /analytics/accessLog` (base URL `https://app.linkila.com/integrations/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-access-log.md) for the provider-specific parameters and requirements.

