# Optform: List Workspace Forms

Retrieves forms from a specific Optform workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/optform/actions/list-workspace-forms/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Optform `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/optform/actions/list-workspace-forms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "4ff18535-b33d-4729-999a-85b7eb080530"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/optform/actions/list-workspace-forms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "4ff18535-b33d-4729-999a-85b7eb080530"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | Example: `4ff18535-b33d-4729-999a-85b7eb080530`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "backgroundColor": "string",
      "buttonColor": "string",
      "buttonTextColor": "string",
      "coverImageUrl": "https://example.com",
      "description": "string",
      "id": "string",
      "mainTextColor": "string",
      "name": "Ava Chen",
      "status": "string",
      "theme": "string",
      "themeVersion": 1,
      "type": "string",
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `backgroundColor` | string |  |
| `buttonColor` | string |  |
| `buttonTextColor` | string |  |
| `coverImageUrl` | string |  |
| `description` | string |  |
| `id` | string |  |
| `mainTextColor` | string |  |
| `name` | string |  |
| `status` | string |  |
| `theme` | string |  |
| `themeVersion` | number |  |
| `type` | string |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Optform API, this operation is `GET /api/Form/all/:workspaceId` (base URL `https://optform.azure-api.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-forms.md) for the provider-specific parameters and requirements.

