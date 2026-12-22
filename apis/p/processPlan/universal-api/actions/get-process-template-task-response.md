# Process Plan: Get Process Template Task Response



```
POST https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-template-task-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Plan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-template-task-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processPlan/actions/get-process-template-task-response/run', {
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
| `processTemplateResponseId` | string | no | Process template response ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "developer_message": "string",
      "http_status_code": 1,
      "message_number": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `developer_message` | string |  |
| `http_status_code` | number |  |
| `message_number` | number |  |

## Native endpoint

Through the native Process Plan API, this operation is `GET /process_template_response/:processTemplateResponseId` (base URL `https://apius0.processplan.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-process-template-task-response.md) for the provider-specific parameters and requirements.

