# Loopy Loyalty: Get Card By ID



```
POST https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-card-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Loopy Loyalty `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-card-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "cid": "RDX5AsgKYa3UZ7"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/loopyLoyalty/actions/get-card-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "cid": "RDX5AsgKYa3UZ7"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cid` | string | yes | Card ID to retrieve. Example: `RDX5AsgKYa3UZ7`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeEvents` | boolean | no | Whether to include card events in the response. Example: `false`. |
| `includeRewards` | boolean | no | Whether to include reward history in the response. Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "card": {
        "campaignId": "string",
        "createTime": "string",
        "customerDetails": {
          "Email Address": "ava@example.com",
          "First Name": "Ava Chen",
          "Mobile Number": "string"
        },
        "id": "string",
        "passStatus": "string",
        "totalRewardsEarned": 1,
        "totalRewardsRedeemed": 1,
        "totalStampsEarned": 1,
        "updateTime": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `card.campaignId` | string | Campaign ID the card belongs to. |
| `card.createTime` | string | Card created timestamp. |
| `card.customerDetails.Email Address` | string | Customer email address. |
| `card.customerDetails.First Name` | string | Customer first name. |
| `card.customerDetails.Mobile Number` | string | Customer mobile number. |
| `card.id` | string | Card ID. |
| `card.passStatus` | string | Current pass status. |
| `card.totalRewardsEarned` | number | Lifetime rewards earned. |
| `card.totalRewardsRedeemed` | number | Lifetime rewards redeemed. |
| `card.totalStampsEarned` | number | Lifetime stamps earned. |
| `card.updateTime` | string | Card updated timestamp. |

## Native endpoint

Through the native Loopy Loyalty API, this operation is `GET /card/:cid` (base URL `https://api.loopyloyalty.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-card-by-id.md) for the provider-specific parameters and requirements.

