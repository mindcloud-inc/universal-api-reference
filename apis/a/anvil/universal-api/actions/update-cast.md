# Anvil: Update Cast

Updates an existing cast in Anvil.

```
POST https://connect.mindcloud.co/v2/universal/apps/anvil/actions/update-cast/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Anvil `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/anvil/actions/update-cast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "variables.eid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/anvil/actions/update-cast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `variables.eid` | string | yes | Provide EID for Update Cast. |
| `variables.name` | string | no | Provide Name for Update Cast. |
| `variables.title` | string | no | Provide Title for Update Cast. |
| `variables.isTemplate` | boolean | no | Provide Is Template for Update Cast. |
| `variables.organizationEid` | string | no | Provide Organization EID for Update Cast. |
| `variables.config` | object | no | Provide Config for Update Cast. |
| `variables.configFile` | file | no | Provide Config File for Update Cast. |
| `variables.file` | file | no | Provide File for Update Cast. |
| `variables.isArchived` | boolean | no | Provide Is Archived for Update Cast. |
| `variables.versionNumber` | number | no | Provide Version Number for Update Cast. |
| `variables.allowedAliasIds[]` | array<string> | no | Provide Allowed Alias Ids for Update Cast. |
| `variables.feedbackRating` | number | no | Provide Feedback Rating for Update Cast. |
| `variables.feedbackMessage` | string | no | Provide Feedback Message for Update Cast. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Anvil API returns.

## Native endpoint

Through the native Anvil API, this operation is `POST /` (base URL `https://graphql.useanvil.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-cast.md) for the provider-specific parameters and requirements.

