# CardClan: List Cards With Workflows

Retrieves CardClan cards with active integration workflows.

```
POST https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/list-cards-with-workflows/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CardClan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/list-cards-with-workflows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cardClan/actions/list-cards-with-workflows/run', {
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
      "data": [
        {}
      ],
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Workflow-enabled cards visible to the authenticated user. |
| `message` | string | Workflow-card lookup result message. |

## Native endpoint

Through the native CardClan API, this operation is `GET /integration/workflow-cards` (base URL `https://app.cardclan.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-cards-with-workflows.md) for the provider-specific parameters and requirements.

