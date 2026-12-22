# Docubee: List Instance Properties

Retrieves properties for a Docubee workflow instance.

```
POST https://connect.mindcloud.co/v2/universal/apps/docubee/actions/list-instance-properties/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docubee `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docubee/actions/list-instance-properties/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docubee/actions/list-instance-properties/run', {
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
| `instanceId` | string | no | The workflow instance ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedOn": "string",
      "instanceId": "string",
      "startedOn": "string",
      "status": "string",
      "templateId": "string",
      "updatedOn": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedOn` | string | When the workflow instance completed. |
| `instanceId` | string | The workflow instance ID. |
| `startedOn` | string | When the workflow instance started. |
| `status` | string | The workflow instance status. |
| `templateId` | string | The workflow template ID. |
| `updatedOn` | string | When the workflow instance was last updated. |

## Native endpoint

Through the native Docubee API, this operation is `GET /instances/:instanceId/properties` (base URL `https://docubee.app/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-instance-properties.md) for the provider-specific parameters and requirements.

