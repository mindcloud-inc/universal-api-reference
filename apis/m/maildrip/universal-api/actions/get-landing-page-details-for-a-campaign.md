# Maildrip: Get landing page details for a campaign



```
POST https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-landing-page-details-for-a-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildrip `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-landing-page-details-for-a-campaign/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildrip/actions/get-landing-page-details-for-a-campaign/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | string | yes | ID of the campaign |

## Response

```json
{
  "success": true,
  "data": [
    {
      "alttext": "string",
      "background_color": "string",
      "button": {},
      "form_fields": [
        {}
      ],
      "headline": "string",
      "logo_url": "https://example.com",
      "success_redirect_url": "https://example.com",
      "tagline": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `alttext` | string |  |
| `background_color` | string |  |
| `button` | object |  |
| `form_fields` | array<object> |  |
| `headline` | string |  |
| `logo_url` | string |  |
| `success_redirect_url` | string |  |
| `tagline` | string |  |

## Native endpoint

Through the native Maildrip API, this operation is `GET /api/v1/campaigns/{campaignId}/landing-page` (base URL `https://api.maildrip.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-landing-page-details-for-a-campaign.md) for the provider-specific parameters and requirements.

