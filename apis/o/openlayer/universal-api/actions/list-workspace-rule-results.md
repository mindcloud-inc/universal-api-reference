# Openlayer: List Workspace Rule Results

Retrieves rule results for a workspace in Openlayer.

```
POST https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-workspace-rule-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Openlayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-workspace-rule-results/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openlayer/actions/list-workspace-rule-results/run', {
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
      "_meta": {},
      "items": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_meta` | object | Pagination metadata. |
| `items` | array<object> | Workspace rule results. |

## Native endpoint

Through the native Openlayer API, this operation is `GET /workspaces/:workspaceId/rule-results` (base URL `https://api.openlayer.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspace-rule-results.md) for the provider-specific parameters and requirements.

