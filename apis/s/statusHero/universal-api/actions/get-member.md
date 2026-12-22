# Status Hero: Get member



```
POST https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/get-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Status Hero `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/get-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "5b73a1de-b26f-46fe-8f61-8355a2d9241b"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/statusHero/actions/get-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "5b73a1de-b26f-46fe-8f61-8355a2d9241b"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The Status Hero member ID or URL slug. Example: `5b73a1de-b26f-46fe-8f61-8355a2d9241b`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "absentDates": [
        "string"
      ],
      "id": "string",
      "role": "string",
      "slug": "string",
      "teamLead": true,
      "user": {},
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `absentDates` | array<string> |  |
| `id` | string |  |
| `role` | string |  |
| `slug` | string |  |
| `teamLead` | boolean |  |
| `user` | object |  |
| `username` | string |  |

## Native endpoint

Through the native Status Hero API, this operation is `GET /members/:id` (base URL `https://service.statushero.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-member.md) for the provider-specific parameters and requirements.

