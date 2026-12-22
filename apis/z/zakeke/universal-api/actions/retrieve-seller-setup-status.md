# Zakeke: Retrieve Seller Setup Status



```
POST https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/retrieve-seller-setup-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zakeke `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/retrieve-seller-setup-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zakeke/actions/retrieve-seller-setup-status/run', {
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
      "connectedWithEStore": true,
      "firstCustomizableProductCreated": true,
      "freeTrialStarted": true,
      "placeTestOrder": true,
      "requirePaymentInformation": true,
      "signupProcessCompleted": true,
      "trialEnd": "string",
      "trialStart": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `connectedWithEStore` | boolean |  |
| `firstCustomizableProductCreated` | boolean |  |
| `freeTrialStarted` | boolean |  |
| `placeTestOrder` | boolean |  |
| `requirePaymentInformation` | boolean |  |
| `signupProcessCompleted` | boolean |  |
| `trialEnd` | string |  |
| `trialStart` | string |  |

## Native endpoint

Through the native Zakeke API, this operation is `GET /v2/sellerSetupStatus` (base URL `https://api.zakeke.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-seller-setup-status.md) for the provider-specific parameters and requirements.

