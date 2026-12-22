# PassKit Coupons: Get Coupon by External ID



```
POST https://connect.mindcloud.co/v2/universal/apps/passKitCoupons/actions/get-coupon-by-external-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PassKit Coupons `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/passKitCoupons/actions/get-coupon-by-external-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "couponCampaignId": "string",
    "externalId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/passKitCoupons/actions/get-coupon-by-external-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "couponCampaignId": "string",
      "externalId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `couponCampaignId` | string | yes | Coupon campaign ID. |
| `externalId` | string | yes | External ID for the coupon. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "campaignId": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "expiryDate": "2026-05-07T12:00:00.000Z",
      "externalId": "string",
      "id": "string",
      "offerId": "string",
      "optOut": true,
      "person": {
        "displayName": "Ava Chen",
        "emailAddress": "ava@example.com",
        "forename": "Ava Chen",
        "surname": "Ava Chen"
      },
      "redemptionDetails": {
        "redemptionCode": "string",
        "redemptionDate": "2026-05-07T12:00:00.000Z"
      },
      "sku": "string",
      "status": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `campaignId` | string |  |
| `created` | date |  |
| `expiryDate` | date |  |
| `externalId` | string |  |
| `id` | string |  |
| `offerId` | string |  |
| `optOut` | boolean |  |
| `person.displayName` | string |  |
| `person.emailAddress` | string |  |
| `person.forename` | string |  |
| `person.surname` | string |  |
| `redemptionDetails.redemptionCode` | string |  |
| `redemptionDetails.redemptionDate` | date |  |
| `sku` | string |  |
| `status` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native PassKit Coupons API, this operation is `GET /coupon/singleUse/coupon/externalId/:couponCampaignId/:externalId` (base URL `https://api.pub2.passkit.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-coupon-by-external-id.md) for the provider-specific parameters and requirements.

