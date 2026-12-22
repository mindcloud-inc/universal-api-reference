# Openlayer: Get Workspace

Retrieves workspace details from the Openlayer API.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "b9ef2789-e1dd-4946-9ab0-189dcee20750"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/get-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "b9ef2789-e1dd-4946-9ab0-189dcee20750"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | Openlayer workspace ID. Default: `b9ef2789-e1dd-4946-9ab0-189dcee20750`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "frameworkCount": 1,
      "id": "string",
      "inviteCount": 1,
      "memberCount": 1,
      "name": "Ava Chen",
      "projectCount": 1,
      "ruleCount": 1,
      "slug": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `frameworkCount` | number |  |
| `id` | string |  |
| `inviteCount` | number |  |
| `memberCount` | number |  |
| `name` | string |  |
| `projectCount` | number |  |
| `ruleCount` | number |  |
| `slug` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Openlayer API, this operation is `GET /workspaces/:workspaceId` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspace.md) for the provider-specific parameters and requirements.

