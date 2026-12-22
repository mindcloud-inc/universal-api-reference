# Push by Techulus: Delete Invite or Team Member



```
POST https://connect.mindcloud.co/v2/universal/apps/pushByTechulus/actions/delete-invite-or-team-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Push by Techulus `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushByTechulus/actions/delete-invite-or-team-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "team": "string",
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushByTechulus/actions/delete-invite-or-team-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "team": "string",
      "email": "ava@example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `team` | string | yes | Team API key supplied from the connection Team credential. |
| `email` | string | yes | Email address of the invite or team member to remove. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Provider status message for the removal request. |
| `success` | boolean | Whether the invite or member removal request succeeded. |

## Native endpoint

Through the native Push by Techulus API, this operation is `DELETE /api/management/v1/teams/invite` (base URL `https://push.techulus.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-invite-or-team-member.md) for the provider-specific parameters and requirements.

