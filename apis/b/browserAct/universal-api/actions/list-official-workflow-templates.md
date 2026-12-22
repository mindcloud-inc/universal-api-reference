# BrowserAct: List Official Workflow Templates

Retrieves official workflow templates from BrowserAct.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/list-official-workflow-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BrowserAct `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/list-official-workflow-templates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/list-official-workflow-templates/run', {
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
| `keyword` | string | no | Optional search keyword for filtering official workflow templates. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "detailUrl": "https://example.com",
      "name": "Ava Chen",
      "recommendDesc": "string",
      "templateId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `detailUrl` | string |  |
| `name` | string |  |
| `recommendDesc` | string |  |
| `templateId` | string |  |

## Native endpoint

Through the native BrowserAct API, this operation is `GET /list-official-workflow-templates` (base URL `https://api.browseract.com/v2/workflow`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-official-workflow-templates.md) for the provider-specific parameters and requirements.

