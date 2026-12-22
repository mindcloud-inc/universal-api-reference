# Explodely: Add Affiliate To Affiliate Referral Contract

Updates an affiliate referral contract in Explodely by adding an affiliate.

```
POST https://connect.mindcloud.co/v2/universal/apps/explodely/actions/add-affiliate-to-affiliate-referral-contract/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Explodely `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/explodely/actions/add-affiliate-to-affiliate-referral-contract/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contractId": "12345",
    "affiliateUsername": "affiliate_username"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/explodely/actions/add-affiliate-to-affiliate-referral-contract/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contractId": "12345",
      "affiliateUsername": "affiliate_username"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contractId` | string | yes | The affiliate referral contract ID. Example: `12345`. |
| `affiliateUsername` | string | yes | The Explodely affiliate username to add to the contract. Example: `affiliate_username`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "added": "string",
      "error": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `added` | string |  |
| `error` | string |  |

## Native endpoint

Through the native Explodely API, this operation is `POST /aff` (base URL `https://explodely.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-affiliate-to-affiliate-referral-contract.md) for the provider-specific parameters and requirements.

