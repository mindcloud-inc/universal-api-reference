# Climbo 2.0: Change Client Status

Updates a client's status in Climbo 2.0.

```
POST https://connect.mindcloud.co/v2/universal/apps/climbo20/actions/change-client-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Climbo 2.0 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/climbo20/actions/change-client-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "clientId": "string",
    "status": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/climbo20/actions/change-client-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "clientId": "string",
      "status": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `clientId` | string | yes | ID of your customer. |
| `status` | string | yes | New customer status. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Climbo 2.0 API returns.

## Native endpoint

Through the native Climbo 2.0 API, this operation is `POST /client/{client_id}/change-status` (base URL `https://api.climbo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/change-client-status.md) for the provider-specific parameters and requirements.

