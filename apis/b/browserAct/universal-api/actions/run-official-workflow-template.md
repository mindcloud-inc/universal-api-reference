# BrowserAct: Run Official Workflow Template

Creates a new task in BrowserAct from an official workflow template.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/run-official-workflow-template/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BrowserAct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/run-official-workflow-template/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/run-official-workflow-template/run', {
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
| `workflowTemplateId` | string | yes | The official BrowserAct workflow template ID to run. |
| `proxyRegion` | string | no | Optional BrowserAct proxy region code. Defaults to US. Default: `US`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inputParametersJson` | string | no | Optional JSON array of {"name","value"} objects matching the template input parameters. |
| `callbackUrl` | string | no | Optional webhook URL to receive the completed task result. |
| `statusChangeCallbackUrl` | string | no | Optional webhook URL to receive task status change events. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "profileId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | The created BrowserAct task ID. |
| `profileId` | string | Returned browser profile ID when BrowserAct provides one. |

## Native endpoint

Through the native BrowserAct API, this operation is `POST /run-task-by-template` (base URL `https://api.browseract.com/v2/workflow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/run-official-workflow-template.md) for the provider-specific parameters and requirements.

