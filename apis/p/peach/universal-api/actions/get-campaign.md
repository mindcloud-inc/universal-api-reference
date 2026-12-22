# Peach: Get Campaign

Retrieves a campaign from Peach.

```
POST https://connect.mindcloud.co/v2/universal/apps/peach/actions/get-campaign/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Peach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/peach/actions/get-campaign/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/peach/actions/get-campaign/run', {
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
| `campaignId` | string | yes | The unique identifier of the campaign to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "campaignGoal": "string",
      "campaignId": "string",
      "currency": {
        "en": "string",
        "he": "string"
      },
      "currencyOptions": [
        "string"
      ],
      "customProperties": [
        {
          "ref": "string",
          "required": true,
          "type": "string"
        }
      ],
      "displayDonations": true,
      "displayGraphicsAbout": true,
      "displayGroups": true,
      "enableInstallments": true,
      "hideButtons": true,
      "internalName": "Ava Chen",
      "isProductGoal": true,
      "name": {
        "en": "Ava Chen",
        "he": "Ava Chen"
      },
      "paymentMethods": [
        "string"
      ],
      "paymentTemplate": "string",
      "productCost": "string",
      "showMoneyGoal": true,
      "supportedLanguages": [
        "string"
      ],
      "telForCustomers": "string",
      "type": "string",
      "updatedAt": 1,
      "urlId": "https://example.com",
      "vouchers": [
        {
          "active": true,
          "amount": "string"
        }
      ],
      "whatsappForCustomers": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `campaignGoal` | string |  |
| `campaignId` | string |  |
| `currency` | object |  |
| `currency.en` | string |  |
| `currency.he` | string |  |
| `currencyOptions` | array<string> |  |
| `customProperties` | array<object> |  |
| `customProperties[].ref` | string |  |
| `customProperties[].required` | boolean |  |
| `customProperties[].type` | string |  |
| `displayDonations` | boolean |  |
| `displayGraphicsAbout` | boolean |  |
| `displayGroups` | boolean |  |
| `enableInstallments` | boolean |  |
| `hideButtons` | boolean |  |
| `internalName` | string |  |
| `isProductGoal` | boolean |  |
| `name` | object |  |
| `name.en` | string |  |
| `name.he` | string |  |
| `paymentMethods` | array<string> |  |
| `paymentTemplate` | string |  |
| `productCost` | string |  |
| `showMoneyGoal` | boolean |  |
| `supportedLanguages` | array<string> |  |
| `telForCustomers` | string |  |
| `type` | string |  |
| `updatedAt` | number |  |
| `urlId` | string |  |
| `vouchers` | array<object> |  |
| `vouchers[].active` | boolean |  |
| `vouchers[].amount` | string |  |
| `whatsappForCustomers` | string |  |

## Native endpoint

Through the native Peach API, this operation is `GET /campaigns/:campaignId` (base URL `https://api.peach-in.com/v4`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-campaign.md) for the provider-specific parameters and requirements.

