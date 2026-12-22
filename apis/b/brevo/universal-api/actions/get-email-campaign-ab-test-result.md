# Brevo: Get Email Campaign AB Test Result



```
POST https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-email-campaign-ab-test-result/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brevo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-email-campaign-ab-test-result/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaignId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/brevo/actions/get-email-campaign-ab-test-result/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaignId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `campaignId` | number | yes | The email campaign identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clickedLinks": {},
      "clickRate": "string",
      "winningVersion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clickedLinks` | object | Clicked links per version. |
| `clickRate` | string | The winning click rate. |
| `winningVersion` | string | The winning version when available. |

## Native endpoint

Through the native Brevo API, this operation is `GET /v3/emailCampaigns/:campaignId/abTestCampaignResult` (base URL `https://api.brevo.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-email-campaign-ab-test-result.md) for the provider-specific parameters and requirements.

