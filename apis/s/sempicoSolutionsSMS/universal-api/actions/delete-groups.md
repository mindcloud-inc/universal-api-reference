# Sempico Solutions SMS: Delete Groups



```
POST https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/delete-groups/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sempico Solutions SMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/delete-groups/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id_group[]": [
      1
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sempicoSolutionsSMS/actions/delete-groups/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id_group[]": [1]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id_group[]` | array<number> | yes | Group IDs to delete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "groupDetails": {
        "command": "string",
        "deleteCount": 1
      },
      "list": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `groupDetails.command` | string | Operation performed. |
| `groupDetails.deleteCount` | number | Number of groups deleted. |
| `list` | array<number> | Deleted group IDs. |

## Native endpoint

Through the native Sempico Solutions SMS API, this operation is `POST /group-delete` (base URL `https://restapi.sempico.solutions/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-groups.md) for the provider-specific parameters and requirements.

