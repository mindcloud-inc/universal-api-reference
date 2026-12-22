# Airwallex: List Global Accounts

Retrieves global account records from Airwallex.

```
POST https://connect.mindcloud.co/v2/universal/apps/airwallex/actions/list-global-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Airwallex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airwallex/actions/list-global-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airwallex/actions/list-global-accounts/run', {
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
      "accountName": "Ava Chen",
      "accountNumber": "string",
      "accountType": "string",
      "countryCode": "string",
      "id": "string",
      "institution": {
        "address": "string",
        "city": "string",
        "name": "Ava Chen",
        "zipCode": "string"
      },
      "nickName": "Ava Chen",
      "requestId": "string",
      "requiredFeatures": [
        {
          "currency": "string",
          "transferMethod": "string"
        }
      ],
      "status": "string",
      "supportedFeatures": [
        {
          "currency": "string",
          "localClearingSystem": "string",
          "routingCodes": [
            {
              "type": "string",
              "value": "string"
            }
          ],
          "transferMethod": "string",
          "type": "string"
        }
      ],
      "swiftCode": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountName` | string |  |
| `accountNumber` | string |  |
| `accountType` | string |  |
| `countryCode` | string |  |
| `id` | string |  |
| `institution.address` | string |  |
| `institution.city` | string |  |
| `institution.name` | string |  |
| `institution.zipCode` | string |  |
| `nickName` | string |  |
| `requestId` | string |  |
| `requiredFeatures[].currency` | string |  |
| `requiredFeatures[].transferMethod` | string |  |
| `status` | string |  |
| `supportedFeatures[].currency` | string |  |
| `supportedFeatures[].localClearingSystem` | string |  |
| `supportedFeatures[].routingCodes[].type` | string |  |
| `supportedFeatures[].routingCodes[].value` | string |  |
| `supportedFeatures[].transferMethod` | string |  |
| `supportedFeatures[].type` | string |  |
| `swiftCode` | string |  |

## Native endpoint

Through the native Airwallex API, this operation is `GET /api/v1/global_accounts` (base URL `https://api-demo.airwallex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-global-accounts.md) for the provider-specific parameters and requirements.

