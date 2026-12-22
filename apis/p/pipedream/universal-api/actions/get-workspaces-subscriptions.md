# Pipedream: Get workspaces's subscriptions

Retrieves subscriptions for a workspace from Pipedream.

```
POST https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-workspaces-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pipedream `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-workspaces-subscriptions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pipedream/actions/get-workspaces-subscriptions/run', {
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
      "emitterId": "string",
      "eventName": "Ava Chen",
      "id": "string",
      "listenerId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `emitterId` | string |  |
| `eventName` | string |  |
| `id` | string |  |
| `listenerId` | string |  |

## Native endpoint

Through the native Pipedream API, this operation is `GET /workspaces/{org_id}/subscriptions` (base URL `https://api.pipedream.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-workspaces-subscriptions.md) for the provider-specific parameters and requirements.

