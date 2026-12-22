# Cloudsmith: Update Organization Team



```
POST https://connect.mindcloud.co/v2/universal/apps/cloudsmith/actions/update-organization-team/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cloudsmith `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cloudsmith/actions/update-organization-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "org": "string",
    "team": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cloudsmith/actions/update-organization-team/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "org": "string",
      "team": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `org` | string | yes | Organization slug. |
| `team` | string | yes | Team slug. |
| `name` | string | no | Updated team name. |
| `description` | string | no | Updated team description. |
| `visibility` | string | no | Updated team visibility. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cloudsmith API returns.

## Native endpoint

Through the native Cloudsmith API, this operation is `PATCH /orgs/:org/teams/:team/` (base URL `https://api.cloudsmith.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-organization-team.md) for the provider-specific parameters and requirements.

