# Grafana: List Alert Rules

Finds alert rules in Grafana.

```
POST https://connect.mindcloud.co/v2/universal/apps/grafana/actions/list-alert-rules/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grafana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grafana/actions/list-alert-rules/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grafana/actions/list-alert-rules/run', {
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
      "condition": "string",
      "folderUid": "string",
      "for": "string",
      "ruleGroup": "string",
      "title": "string",
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `condition` | string |  |
| `folderUid` | string |  |
| `for` | string |  |
| `ruleGroup` | string |  |
| `title` | string |  |
| `uid` | string |  |

## Native endpoint

Through the native Grafana API, this operation is `GET /v1/provisioning/alert-rules` (base URL `https://apps78aa.grafana.net/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alert-rules.md) for the provider-specific parameters and requirements.

