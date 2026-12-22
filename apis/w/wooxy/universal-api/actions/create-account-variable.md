# Wooxy: Create Account Variable

Creates a new account variable in Wooxy.

```
POST https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/create-account-variable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Wooxy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/create-account-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "stageThreeVar",
    "value": "stage three value"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wooxy/actions/create-account-variable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "stageThreeVar",
      "value": "stage three value"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Variable name in lowerCamelCase format. Example: `stageThreeVar`. |
| `value` | string | yes | Variable value as a string. Example: `stage three value`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Wooxy API returns.

## Native endpoint

Through the native Wooxy API, this operation is `POST v3/global-variables/create` (base URL `https://api.wooxy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-account-variable.md) for the provider-specific parameters and requirements.

