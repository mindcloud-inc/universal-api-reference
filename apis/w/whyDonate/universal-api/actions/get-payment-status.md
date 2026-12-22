# WhyDonate: Get Payment Status



```
POST https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/get-payment-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WhyDonate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/get-payment-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "slug": "save-the-children"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whyDonate/actions/get-payment-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "slug": "save-the-children"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `slug` | string | yes | Fundraiser slug used when checking payment status. Example: `save-the-children`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chargesEnabled": true,
      "detailsSubmitted": true,
      "onboardingApproval": "string",
      "payoutEnabled": true,
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chargesEnabled` | boolean |  |
| `detailsSubmitted` | boolean |  |
| `onboardingApproval` | string |  |
| `payoutEnabled` | boolean |  |
| `status` | boolean |  |

## Native endpoint

Through the native WhyDonate API, this operation is `GET /fundraiser/payment/status/` (base URL `https://fundraiser.whydonate.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payment-status.md) for the provider-specific parameters and requirements.

