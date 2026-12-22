# Reply: Get Templates



```
POST https://connect.mindcloud.co/v2/universal/apps/reply/actions/get-templates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reply `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reply/actions/get-templates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reply/actions/get-templates/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "communityTemplates": [
        {}
      ],
      "orgTemplates": [
        {}
      ],
      "teamTemplates": [
        {}
      ],
      "userTemplates": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `communityTemplates` | array<object> | Templates available from the Reply community. |
| `orgTemplates` | array<object> | Templates available at the organization level. |
| `teamTemplates` | array<object> | Templates shared by the team. |
| `userTemplates` | array<object> | Templates owned by the current user. |

## Native endpoint

Through the native Reply API, this operation is `GET /v1/templates` (base URL `https://api.reply.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-templates.md) for the provider-specific parameters and requirements.

