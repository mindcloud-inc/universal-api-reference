# Supabugs: List Lookup Values

Retrieves issue lookup values from Supabugs.

```
POST https://connect.mindcloud.co/v2/universal/apps/supabugs/actions/list-lookup-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Supabugs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supabugs/actions/list-lookup-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supabugs/actions/list-lookup-values/run', {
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
| `type` | string | no | Lookup type: bug_type, bug_severity, bug_priority, or bug_status. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": "string",
      "color": "string",
      "id": "string",
      "isFinal": true,
      "isInitial": true,
      "name": "Ava Chen",
      "order": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | string |  |
| `color` | string |  |
| `id` | string |  |
| `isFinal` | boolean |  |
| `isInitial` | boolean |  |
| `name` | string |  |
| `order` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Supabugs API, this operation is `GET /lov` (base URL `https://api.supabugs.io/api/public/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-lookup-values.md) for the provider-specific parameters and requirements.

