# Nanonets OCR: List Available Workflow Types



```
POST https://connect.mindcloud.co/v2/universal/apps/nanonetsOCR/actions/list-available-workflow-types/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Nanonets OCR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nanonetsOCR/actions/list-available-workflow-types/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nanonetsOCR/actions/list-available-workflow-types/run', {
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
      "workflowTypes": [
        {
          "description": "string",
          "id": "string",
          "name": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `workflowTypes[].description` | string |  |
| `workflowTypes[].id` | string |  |
| `workflowTypes[].name` | string |  |

## Native endpoint

Through the native Nanonets OCR API, this operation is `GET /workflow_types` (base URL `https://app.nanonets.com/api/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-available-workflow-types.md) for the provider-specific parameters and requirements.

