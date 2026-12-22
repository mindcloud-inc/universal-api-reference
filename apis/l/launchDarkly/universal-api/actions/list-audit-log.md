# LaunchDarkly: List Audit Log

Retrieves audit log entries from LaunchDarkly.

```
POST https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-audit-log/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LaunchDarkly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-audit-log/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchDarkly/actions/list-audit-log/run', {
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
      "accesses": [
        {}
      ],
      "accountId": "string",
      "date": 1,
      "description": "string",
      "id": "string",
      "kind": "string",
      "links": {},
      "member": {},
      "name": "Ava Chen",
      "shortDescription": "string",
      "target": {},
      "title": "string",
      "token": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accesses` | array<object> |  |
| `accountId` | string |  |
| `date` | number |  |
| `description` | string |  |
| `id` | string |  |
| `kind` | string |  |
| `links` | object |  |
| `member` | object |  |
| `name` | string |  |
| `shortDescription` | string |  |
| `target` | object |  |
| `title` | string |  |
| `token` | object |  |

## Native endpoint

Through the native LaunchDarkly API, this operation is `GET /auditlog` (base URL `https://app.launchdarkly.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-audit-log.md) for the provider-specific parameters and requirements.

