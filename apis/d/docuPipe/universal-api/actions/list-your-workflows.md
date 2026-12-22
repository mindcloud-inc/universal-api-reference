# DocuPipe: List your Workflows

Retrieves workflows from DocuPipe.

```
POST https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/list-your-workflows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DocuPipe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/list-your-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docuPipe/actions/list-your-workflows/run', {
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
      "timestamp": "string",
      "workflowContents": {},
      "workflowId": "string",
      "workflowName": "Ava Chen",
      "workflowTrigger": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `timestamp` | string | Timestamp of the workflow creation. |
| `workflowContents` | object | The details of the workflow. Currently this will always be a dictionary with key being 'step' and value being StandardizeStep, StandardizeReviewStep, ClassifyStandardizeStep, SplitStandardizeStep, or SplitClassifyStandardizeStep. |
| `workflowId` | string | Unique identifier of the workflow. |
| `workflowName` | string | Name of the workflow. |
| `workflowTrigger` | object | The trigger that activates the workflow. |

## Native endpoint

Through the native DocuPipe API, this operation is `GET /workflows` (base URL `https://app.docupipe.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-your-workflows.md) for the provider-specific parameters and requirements.

