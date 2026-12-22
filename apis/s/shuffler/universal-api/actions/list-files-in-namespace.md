# Shuffler: List Files in Namespace

Retrieves files in a Shuffler namespace.

```
POST https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-files-in-namespace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shuffler `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-files-in-namespace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "category": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shuffler/actions/list-files-in-namespace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "category": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `category` | string | yes | Category path parameter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filename": "Ava Chen",
      "id": "string",
      "namespace": "Ava Chen",
      "orgId": "string",
      "workflowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filename` | string |  |
| `id` | string |  |
| `namespace` | string |  |
| `orgId` | string |  |
| `workflowId` | string |  |

## Native endpoint

Through the native Shuffler API, this operation is `GET /files/namespaces/{category}` (base URL `https://shuffler.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-files-in-namespace.md) for the provider-specific parameters and requirements.

