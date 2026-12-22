# Webex: Delete Membership

Deletes an existing membership from Webex.

```
POST https://connect.mindcloud.co/v2/universal/apps/webex/actions/delete-membership/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Webex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webex/actions/delete-membership/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "membershipId": "Y2lzY29zcGFyazovL3VzL01FTUJFUlNISVAv..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webex/actions/delete-membership/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "membershipId": "Y2lzY29zcGFyazovL3VzL01FTUJFUlNISVAv..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `membershipId` | string | yes | Membership identifier. Example: `Y2lzY29zcGFyazovL3VzL01FTUJFUlNISVAv...`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Webex API returns.

## Native endpoint

Through the native Webex API, this operation is `DELETE /memberships/:membershipId` (base URL `https://webexapis.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-membership.md) for the provider-specific parameters and requirements.

