# Clappia: Get App Workflow

Retrieves app workflow details from Clappia.

```
POST https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-app-workflow/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Clappia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-app-workflow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "appId": "string",
    "triggerType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clappia/actions/get-app-workflow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "appId": "string",
      "triggerType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appId` | string | yes | Clappia app ID. |
| `triggerType` | string | yes | Workflow trigger type such as newSubmission, editSubmission, or reviewSubmission. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "lastUpdatedAt": 1,
      "lastUpdatedBy": {},
      "steps": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number |  |
| `lastUpdatedAt` | number |  |
| `lastUpdatedBy` | object |  |
| `steps` | object |  |

## Native endpoint

Through the native Clappia API, this operation is `GET /workflowdefinitionv2/getWorkflow` (base URL `https://api-public-v4.clappia.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-app-workflow.md) for the provider-specific parameters and requirements.

