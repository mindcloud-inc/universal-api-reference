# Tricentis qTest: List Recently Updated Defects

Retrieves recently updated defects from Tricentis qTest.

```
POST https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-recently-updated-defects/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tricentis qTest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-recently-updated-defects/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "startTime": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tricentisQTest/actions/list-recently-updated-defects/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "startTime": "string"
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
| `startTime` | string | yes | URL-encoded timestamp since when defects have been updated. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "connection_id": 1,
      "external_defect_id": "string",
      "external_project_id": "string",
      "id": 1,
      "name": "Ava Chen",
      "web_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connection_id` | number |  |
| `external_defect_id` | string |  |
| `external_project_id` | string |  |
| `id` | number |  |
| `name` | string |  |
| `web_url` | string |  |

## Native endpoint

Through the native Tricentis qTest API, this operation is `GET /projects/{projectId}/defects/last-change` (base URL `https://mindcloudapps.qtestnet.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recently-updated-defects.md) for the provider-specific parameters and requirements.

