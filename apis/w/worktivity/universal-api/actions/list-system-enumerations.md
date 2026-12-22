# Worktivity: List System Enumerations

Retrieves system enumeration values from Worktivity.

```
POST https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/list-system-enumerations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Worktivity `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/list-system-enumerations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/worktivity/actions/list-system-enumerations/run', {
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
      "description": "string",
      "enums": [
        {}
      ],
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string | Enumeration group description. |
| `enums` | array<object> | Available enum values for this group. |
| `title` | string | Enumeration group name. |

## Native endpoint

Through the native Worktivity API, this operation is `GET /Definition/ListEnums` (base URL `https://open-api.useworktivity.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-system-enumerations.md) for the provider-specific parameters and requirements.

