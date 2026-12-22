# BlueSnap: Retrieve Card Info

Retrieves card information from BlueSnap.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/retrieve-card-info/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlueSnap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/retrieve-card-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cardNumber": "411111"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/retrieve-card-info/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cardNumber": "411111"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cardNumber` | string | yes | Card BIN or card number to resolve metadata. Default: `411111`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "binCategory": "string",
      "cardCategory": "string",
      "cardRegulated": "string",
      "cardType": "string",
      "issuingBank": "string",
      "issuingCountryCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `binCategory` | string | BIN category. |
| `cardCategory` | string | Card category. |
| `cardRegulated` | string | Regulation indicator. |
| `cardType` | string | Card brand. |
| `issuingBank` | string | Issuing bank name. |
| `issuingCountryCode` | string | Issuing country ISO code. |

## Native endpoint

Through the native BlueSnap API, this operation is `POST /tools/credit-card-info-resolver` (base URL `https://sandbox.bluesnap.com/services/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-card-info.md) for the provider-specific parameters and requirements.

