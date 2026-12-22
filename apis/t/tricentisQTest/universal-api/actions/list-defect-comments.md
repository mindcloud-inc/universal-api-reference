# Tricentis qTest: List Defect Comments

Retrieves defect comments from Tricentis qTest.

```
POST https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-defect-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tricentis qTest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-defect-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "idOrKey": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-defect-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "idOrKey": "string"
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
| `idOrKey` | string | yes | PID or ID of the Defect. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": {},
      "body": "string",
      "created_date": "2026-05-07T12:00:00.000Z",
      "id": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | object |  |
| `body` | string |  |
| `created_date` | date |  |
| `id` | number |  |

## Native endpoint

Through the native Tricentis qTest API, this operation is `GET /projects/{projectId}/defects/{idOrKey}/comments` (base URL `https://mindcloudapps.qtestnet.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-defect-comments.md) for the provider-specific parameters and requirements.

