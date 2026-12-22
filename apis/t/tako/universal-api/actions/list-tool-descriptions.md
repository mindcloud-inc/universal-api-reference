# Tako: List Tool Descriptions

Retrieves tool descriptions from Tako.

```
POST https://connect.mindcloud.co/v2/universal/apps/tako/actions/list-tool-descriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tako `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tako/actions/list-tool-descriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tako/actions/list-tool-descriptions/run', {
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
| `indexIds` | string | no | Optional comma-separated index IDs to scope the returned tool descriptions. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "search_tools": [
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
| `search_tools` | array<object> | List of Tako search tool descriptors. |

## Native endpoint

Through the native Tako API, this operation is `GET /v1/tako_tools_description` (base URL `https://tako.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tool-descriptions.md) for the provider-specific parameters and requirements.

