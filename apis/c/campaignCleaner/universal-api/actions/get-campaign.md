# Campaign Cleaner: Get Campaign

Retrieves a campaign from Campaign Cleaner.

```
POST https://connect.mindcloud.co/v2/universal/apps/campaignCleaner/actions/get-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Campaign Cleaner `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/campaignCleaner/actions/get-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/campaignCleaner/actions/get-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaign.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaign.id` | string | yes | The campaign ID to retrieve. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaign.minimize_html` | boolean | no | When enabled, removes extra whitespace from the returned campaign HTML to reduce payload size. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaign": {},
      "error": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaign` | object | Full processed campaign payload including settings, campaign_html, deliverability metrics, and summary arrays. |
| `error` | string | Provider-level error message when the campaign could not be returned. |

## Native endpoint

Through the native Campaign Cleaner API, this operation is `POST /v1/get_campaign` (base URL `https://api.campaigncleaner.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign.md) for the provider-specific parameters and requirements.

