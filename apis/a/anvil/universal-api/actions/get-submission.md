# Anvil: Get Submission

Retrieves a single submission from Anvil.

```
POST https://connect.mindcloud.co/v2/universal/apps/anvil/actions/get-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anvil `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anvil/actions/get-submission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.organizationSlug": "string",
    "variables.forgeEidOrSlug": "string",
    "variables.eid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anvil/actions/get-submission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "variables.organizationSlug": "string",
      "variables.forgeEidOrSlug": "string",
      "variables.eid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `variables.organizationSlug` | string | yes | Provide Organization Slug for Get Submission. |
| `variables.forgeEidOrSlug` | string | yes | Provide Forge EID Or Slug for Get Submission. |
| `variables.eid` | string | yes | Provide EID for Get Submission. |
| `variables.forceCreate` | boolean | no | Provide Force Create for Get Submission. |
| `variables.timezone` | string | no | Provide Timezone for Get Submission. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Anvil API returns.

## Native endpoint

Through the native Anvil API, this operation is `POST /` (base URL `https://graphql.useanvil.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-submission.md) for the provider-specific parameters and requirements.

