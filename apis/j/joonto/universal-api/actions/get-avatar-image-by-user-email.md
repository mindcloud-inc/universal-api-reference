# Joonto: Get Avatar Image By User Email



```
POST https://connect.mindcloud.co/v2/universal/apps/joonto/actions/get-avatar-image-by-user-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Joonto `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/joonto/actions/get-avatar-image-by-user-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/joonto/actions/get-avatar-image-by-user-email/run', {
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
| `email` | string | no |  |
| `size` | string | no | Default: `thumbnail`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Joonto API returns.

## Native endpoint

Through the native Joonto API, this operation is `GET /api/Images/GetByUserEmail` (base URL `https://api.joonto.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-avatar-image-by-user-email.md) for the provider-specific parameters and requirements.

