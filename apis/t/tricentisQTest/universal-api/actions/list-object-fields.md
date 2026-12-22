# Tricentis qTest: List Object Fields

Retrieves object fields from Tricentis qTest.

```
POST https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-object-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tricentis qTest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-object-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "objectType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-object-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "objectType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes | ID of the qTest project. |
| `objectType` | string | yes | Object type, such as releases, builds, requirements, test-cases, test-steps, defects, or test-runs. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowed_values": [
        {}
      ],
      "attribute_type": "string",
      "constrained": true,
      "id": 1,
      "label": "string",
      "multiple": true,
      "required": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowed_values` | array<object> |  |
| `attribute_type` | string |  |
| `constrained` | boolean |  |
| `id` | number |  |
| `label` | string |  |
| `multiple` | boolean |  |
| `required` | boolean |  |

## Native endpoint

Through the native Tricentis qTest API, this operation is `GET /projects/{projectId}/settings/{objectType}/fields` (base URL `https://mindcloudapps.qtestnet.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-object-fields.md) for the provider-specific parameters and requirements.

