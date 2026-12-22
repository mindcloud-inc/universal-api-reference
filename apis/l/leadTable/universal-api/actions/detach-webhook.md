# LeadTable: Detach webhook



```
POST https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/detach-webhook/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LeadTable `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/detach-webhook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "topic": "Change status",
    "layer": "Agency",
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leadTable/actions/detach-webhook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "topic": "Change status",
      "layer": "Agency",
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `topic` | list | yes | Webhook topic to detach. One of: `Change status`, `Delete lead`, `New lead`, `New table`, `Update lead`. |
| `layer` | list | yes | Scope level where the webhook is attached. One of: `Agency`, `Customer`, `Table`. |
| `url` | string | yes | The exact webhook URL that should be detached. |
| `campaignID` | string | no | Campaign ID when detaching a table-level webhook. |
| `customerID` | string | no | Customer ID when detaching a customer-level webhook. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "removed": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `removed` | boolean | Whether the webhook was detached. |

## Native endpoint

Through the native LeadTable API, this operation is `POST /removeWebhook` (base URL `https://api.lead-table.com/api/v3/external`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/detach-webhook.md) for the provider-specific parameters and requirements.

