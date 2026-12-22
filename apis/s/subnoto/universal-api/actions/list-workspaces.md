# Subnoto: List Workspaces



```
POST https://connect.mindcloud.co/v2/universal/apps/subnoto/actions/list-workspaces/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Subnoto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/subnoto/actions/list-workspaces/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/subnoto/actions/list-workspaces/run', {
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
| `page` | number | no | The page number to return. Defaults to 1. Default: `1`. |
| `limit` | number | no | The number of workspaces to return per page. Defaults to 50 and cannot exceed 50. Default: `50`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {},
      "workspaces": [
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
| `pagination` | object | Pagination metadata for the workspace list response. |
| `workspaces` | array<object> | The workspaces the authenticated API key owner is a member of. |

## Native endpoint

Through the native Subnoto API, this operation is `POST /public/workspace/list` (base URL `https://app.subnoto.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-workspaces.md) for the provider-specific parameters and requirements.

