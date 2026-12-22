# Rownd Data Privacy: Retrieve Group Member



```
POST https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/retrieve-group-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rownd Data Privacy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/retrieve-group-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "group": "string",
    "member": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rowndDataPrivacy/actions/retrieve-group-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "group": "string",
      "member": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `group` | string | yes | Rownd group identifier. |
| `member` | string | yes | Rownd group member identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "group_id": "string",
      "id": "string",
      "roles": [
        "string"
      ],
      "state": "string",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `group_id` | string | Rownd group identifier. |
| `id` | string | Group member identifier. |
| `roles` | array<string> | Roles granted to the member. |
| `state` | string | Membership state. |
| `user_id` | string | Rownd user identifier. |

## Native endpoint

Through the native Rownd Data Privacy API, this operation is `GET /groups/:group/members/:member` (base URL `https://api.rownd.io/applications/{{credentials.appId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-group-member.md) for the provider-specific parameters and requirements.

