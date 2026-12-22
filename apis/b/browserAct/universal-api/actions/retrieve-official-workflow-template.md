# BrowserAct: Retrieve Official Workflow Template

Retrieves an official workflow template from BrowserAct.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-official-workflow-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BrowserAct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-official-workflow-template/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowTemplateId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-official-workflow-template/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowTemplateId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowTemplateId` | string | yes | Official BrowserAct workflow template ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createAt": "string",
      "description": "string",
      "detailUrl": "https://example.com",
      "id": "string",
      "name": "Ava Chen",
      "publishAt": "string",
      "recommendDesc": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createAt` | string | Template creation timestamp. |
| `description` | string | Template description. |
| `detailUrl` | string | Public template detail URL. |
| `id` | string | Workflow template ID. |
| `name` | string | Template name. |
| `publishAt` | string | Template publish timestamp. |
| `recommendDesc` | string | Recommended use case description. |

## Native endpoint

Through the native BrowserAct API, this operation is `GET /get-official-workflow-template` (base URL `https://api.browseract.com/v2/workflow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-official-workflow-template.md) for the provider-specific parameters and requirements.

