# Pingdom: List Checks



```
POST https://connect.mindcloud.co/v2/universal/apps/pingdom/actions/list-checks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pingdom `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pingdom/actions/list-checks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pingdom/actions/list-checks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `showEncryption` | boolean | no | Include the encryption setting for each check. |
| `includeTags` | boolean | no | Include the tag list for each check. |
| `includeSeverity` | boolean | no | Include the severity level for each check. |
| `tags` | string | no | Comma-separated tag list used to filter returned checks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": 1,
      "hostname": "Ava Chen",
      "id": 1,
      "ipv6": true,
      "lastdownend": 1,
      "lastdownstart": 1,
      "lasterrortime": 1,
      "lastresponsetime": 1,
      "lasttesttime": 1,
      "name": "Ava Chen",
      "resolution": 1,
      "status": "string",
      "tags": [
        {}
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | number | UNIX time when the check was created. |
| `hostname` | string | Target hostname. |
| `id` | number | Check identifier. |
| `ipv6` | boolean | Whether the check uses IPv6. |
| `lastdownend` | number | UNIX time when the last downtime ended. |
| `lastdownstart` | number | UNIX time when the last downtime started. |
| `lasterrortime` | number | UNIX time of the last error, when present. |
| `lastresponsetime` | number | Response time of the last test in milliseconds. |
| `lasttesttime` | number | UNIX time of the last executed test. |
| `name` | string | Check name. |
| `resolution` | number | Check interval in minutes. |
| `status` | string | Current check status. |
| `tags` | array<object> | Tags assigned to the check. |
| `type` | string | Check type. |

## Native endpoint

Through the native Pingdom API, this operation is `GET /checks` (base URL `https://api.pingdom.com/api/3.1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-checks.md) for the provider-specific parameters and requirements.

