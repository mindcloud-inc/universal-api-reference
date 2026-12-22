# LoginRadius: Create Organization

Creates a new organization in LoginRadius.

```
POST https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/create-organization/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LoginRadius `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/create-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "MindCloud Stage3 Organization"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loginRadius/actions/create-organization/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "MindCloud Stage3 Organization"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes | Organization name. Example: `MindCloud Stage3 Organization`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native LoginRadius API returns.

## Native endpoint

Through the native LoginRadius API, this operation is `POST /v2/manage/organizations` (base URL `https://api.loginradius.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-organization.md) for the provider-specific parameters and requirements.

