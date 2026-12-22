# Pipedream: Get a workspace

Retrieves details for a workspace from Pipedream.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-a-workspace/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-a-workspace/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workspaceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-a-workspace/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workspaceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `workspaceId` | string | yes | The workspace identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dailyCreditsQuota": 1,
      "dailyCreditsUsed": 1,
      "email": "ava@example.com",
      "id": "string",
      "name": "Ava Chen",
      "orgname": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dailyCreditsQuota` | number |  |
| `dailyCreditsUsed` | number |  |
| `email` | string |  |
| `id` | string |  |
| `name` | string |  |
| `orgname` | string |  |

## Native endpoint

Through the native Pipedream API, this operation is `GET /workspaces/{org_id}` (base URL `https://api.pipedream.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-a-workspace.md) for the provider-specific parameters and requirements.

