# Anvil: Get Weld

Retrieves a single weld from Anvil.

```
POST https://connect.mindcloud.co/v2/universal/apps/anvil/actions/get-weld/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anvil `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anvil/actions/get-weld/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anvil/actions/get-weld/run', {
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
| `variables.eid` | string | no | Provide EID for Get Weld. |
| `variables.slug` | string | no | Provide Slug for Get Weld. |
| `variables.organizationSlug` | string | no | Provide Organization Slug for Get Weld. |
| `variables.versionNumber` | number | no | Provide Version Number for Get Weld. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Anvil API returns.

## Native endpoint

Through the native Anvil API, this operation is `POST /` (base URL `https://graphql.useanvil.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-weld.md) for the provider-specific parameters and requirements.

