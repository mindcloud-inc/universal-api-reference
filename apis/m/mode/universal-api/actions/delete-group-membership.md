# Mode: Delete Group Membership

Remove a member from a group in a Mode workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/mode/actions/delete-group-membership/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mode/actions/delete-group-membership/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupToken": "string",
    "membershipToken": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mode/actions/delete-group-membership/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupToken": "string",
      "membershipToken": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `groupToken` | string | yes | Mode group token. |
| `membershipToken` | string | yes | Mode group membership token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Links": {},
      "memberToken": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Links` | object | Mode HAL links. |
| `memberToken` | string | Mode member token. |
| `token` | string | Mode group membership token. |

## Native endpoint

Through the native Mode API, this operation is `DELETE /groups/[:groupToken]/memberships/[:membershipToken]` (base URL `https://app.mode.com/api/{{credentials.workspace}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-group-membership.md) for the provider-specific parameters and requirements.

