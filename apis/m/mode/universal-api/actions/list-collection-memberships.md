# Mode: List Collection Memberships

List memberships for a specific collection in a Mode workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/mode/actions/list-collection-memberships/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mode `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mode/actions/list-collection-memberships/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "space": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mode/actions/list-collection-memberships/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "space": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `space` | string | yes | Mode collection token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "Forms": {},
      "Links": {},
      "memberId": "Ava Chen",
      "memberToken": "string",
      "memberType": "string",
      "token": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Member email address. |
| `Forms` | object | Mode HAL forms. |
| `Links` | object | Mode HAL links. |
| `memberId` | string | Mode member identifier. |
| `memberToken` | string | Mode member token. |
| `memberType` | string | Mode member type. |
| `token` | string | Mode collection membership token. |

## Native endpoint

Through the native Mode API, this operation is `GET /spaces/[:space]/memberships` (base URL `https://app.mode.com/api/{{credentials.workspace}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-collection-memberships.md) for the provider-specific parameters and requirements.

