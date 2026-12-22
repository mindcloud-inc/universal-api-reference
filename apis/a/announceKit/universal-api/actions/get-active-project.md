# AnnounceKit: Get Active Project

Retrieves the active project from AnnounceKit.

```
POST https://connect.mindcloud.co/v2/universal/apps/announceKit/actions/get-active-project/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AnnounceKit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/announceKit/actions/get-active-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/announceKit/actions/get-active-project/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string | AnnounceKit project id. |
| `name` | string | AnnounceKit active project name. |

## Native endpoint

Through the native AnnounceKit API, this operation is `POST /gq/v2` (base URL `https://announcekit.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-active-project.md) for the provider-specific parameters and requirements.

