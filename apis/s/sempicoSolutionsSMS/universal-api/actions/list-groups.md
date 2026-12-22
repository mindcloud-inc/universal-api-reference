# Sempico Solutions SMS: List Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/list-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sempico Solutions SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/list-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/list-groups/run', {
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
| `limit` | number | no | Number of groups to return. Default: `10`. |
| `offset` | number | no | Page offset for group listing. Default: `0`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id_group` | number | no | Optional group ID to return one specific group. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "groupDetails": {
        "countAll": 1,
        "countResult": 1,
        "limit": 1,
        "offset": 1
      },
      "list": {
        "id_group": 1,
        "name_group": "Ava Chen",
        "numbers_count": 1,
        "on_birth": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `groupDetails.countAll` | number | Total matching groups. |
| `groupDetails.countResult` | number | Number of groups returned. |
| `groupDetails.limit` | number | Requested limit. |
| `groupDetails.offset` | number | Requested offset. |
| `list` | array<object> | Group records. |
| `list.id_group` | number | Group ID. |
| `list.name_group` | string | Group name. |
| `list.numbers_count` | number | Number of phone numbers in the group. |
| `list.on_birth` | boolean | Whether birthday greetings are enabled. |

## Native endpoint

Through the native Sempico Solutions SMS API, this operation is `POST /group` (base URL `https://restapi.sempico.solutions/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-groups.md) for the provider-specific parameters and requirements.

