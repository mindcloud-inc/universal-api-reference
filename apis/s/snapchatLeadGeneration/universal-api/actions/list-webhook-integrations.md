# Snapchat Lead Generation: List Webhook Integrations

Retrieves webhook integrations for a form in Snapchat Lead Generation.

```
POST https://connect.mindcloud.co/v2/universal/apps/snapchatLeadGeneration/actions/list-webhook-integrations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Snapchat Lead Generation `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapchatLeadGeneration/actions/list-webhook-integrations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapchatLeadGeneration/actions/list-webhook-integrations/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | string | yes | The Snapchat lead generation form ID whose webhook integrations you want to list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "partnerIntegrations": [
        {
          "adAccountId": "string",
          "connectionId": "string",
          "genericWebhookHandlerInfo": {
            "webhookUrl": "https://example.com"
          },
          "integrationId": "string",
          "partnerType": "string"
        }
      ],
      "request_id": "string",
      "request_status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `partnerIntegrations[].adAccountId` | string |  |
| `partnerIntegrations[].connectionId` | string |  |
| `partnerIntegrations[].genericWebhookHandlerInfo.webhookUrl` | string |  |
| `partnerIntegrations[].integrationId` | string |  |
| `partnerIntegrations[].partnerType` | string |  |
| `request_id` | string |  |
| `request_status` | string |  |

## Native endpoint

Through the native Snapchat Lead Generation API, this operation is `GET /lead_gen/forms/:formId/integrations` (base URL `https://adsapi.snapchat.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-webhook-integrations.md) for the provider-specific parameters and requirements.

