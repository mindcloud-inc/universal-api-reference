# actiTIME: List Time Zone Groups

Retrieves time zone groups from actiTIME.

```
POST https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-time-zone-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a actiTIME `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-time-zone-groups/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/list-time-zone-groups/run', {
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
| `name` | string | no | Exact time zone group name match, case-insensitive. |
| `sort` | string | no | Sorting tokens like +name or -name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "default": true,
      "id": 1,
      "name": "Ava Chen",
      "timeZoneId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `default` | boolean | Whether the time zone group is the default. |
| `id` | number | Unique time zone group identifier. |
| `name` | string | Time zone group name. |
| `timeZoneId` | string | IANA time zone identifier. |

## Native endpoint

Through the native actiTIME API, this operation is `GET /timeZoneGroups` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-time-zone-groups.md) for the provider-specific parameters and requirements.

