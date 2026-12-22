# ITM Platform: List Project Change History



```
POST https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-project-change-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ITM Platform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-project-change-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iTMPlatform/actions/list-project-change-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | The ITM Platform project ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "budgetAccounts": [
        1
      ],
      "documents": [
        1
      ],
      "progressReports": [
        1
      ],
      "projectGeneral": [
        1
      ],
      "revenue": [
        1
      ],
      "risks": [
        1
      ],
      "tasks": [
        1
      ],
      "users": [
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
| `budgetAccounts` | array<number> |  |
| `documents` | array<number> |  |
| `progressReports` | array<number> |  |
| `projectGeneral` | array<number> |  |
| `revenue` | array<number> |  |
| `risks` | array<number> |  |
| `tasks` | array<number> |  |
| `users` | array<number> |  |

## Native endpoint

Through the native ITM Platform API, this operation is `GET /Projects/{ProjectId}/changeHistory` (base URL `https://api.itmplatform.com/{{credentials.company}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-project-change-history.md) for the provider-specific parameters and requirements.

