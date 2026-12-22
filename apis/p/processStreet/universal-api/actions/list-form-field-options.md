# Process Street: List Form Field Options



```
POST https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-form-field-options/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Process Street `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-form-field-options/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowId": "string",
    "formFieldId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/processStreet/actions/list-form-field-options/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowId": "string",
      "formFieldId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workflowId` | string | yes | The ID of the workflow. |
| `formFieldId` | string | yes | The ID of the form field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "label": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `label` | string |  |
| `value` | string |  |

## Native endpoint

Through the native Process Street API, this operation is `GET /workflows/:workflowId/form-fields/:formFieldId/options` (base URL `https://public-api.process.st/api/v1.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-form-field-options.md) for the provider-specific parameters and requirements.

