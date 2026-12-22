# MOBIDI: Create Token For User

Creates a user access token in MOBIDI.

```
POST https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/create-token-for-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MOBIDI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/create-token-for-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen",
    "password": "string",
    "tokenTarget": "Any"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mOBIDI/actions/create-token-for-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen",
      "password": "string",
      "tokenTarget": "Any"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | MOBIDI username to mint a token for. |
| `password` | string | yes | MOBIDI password paired with the username. |
| `tokenTarget` | string | yes | Target scope for the generated token. Default: `Any`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MOBIDI API returns.

## Native endpoint

Through the native MOBIDI API, this operation is `GET /MobidiTokenHandler` (base URL `https://servis2.dece.com.tr`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-token-for-user.md) for the provider-specific parameters and requirements.

