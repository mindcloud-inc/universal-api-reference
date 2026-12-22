# lemlist: List Campaign Leads

Retrieves leads from a lemlist campaign.

```
POST https://connect.mindcloud.co/v2/universal/apps/lemlist/actions/list-campaign-leads/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a lemlist `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lemlist/actions/list-campaign-leads/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "campaign_123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lemlist/actions/list-campaign-leads/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "campaign_123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | The ID of the campaign to retrieve leads from. Example: `campaign_123`. |
| `state` | string | no | Filter leads by their current state. Example: `scanned`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contactId": "string",
      "id": "string",
      "state": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contactId` | string |  |
| `id` | string |  |
| `state` | string |  |

## Native endpoint

Through the native lemlist API, this operation is `GET /campaigns/:campaignId/leads/` (base URL `https://api.lemlist.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-campaign-leads.md) for the provider-specific parameters and requirements.

