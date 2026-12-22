# IPQS Fraud and Risk Scoring: Score IP Transaction

Retrieves transaction risk scoring for an IP from IPQS.

```
POST https://connect.mindcloud.co/v2/universal/apps/iPQSFraudAndRiskScoring/actions/score-ip-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IPQS Fraud and Risk Scoring `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPQSFraudAndRiskScoring/actions/score-ip-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ip": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPQSFraudAndRiskScoring/actions/score-ip-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ip": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | yes | IPv4 or IPv6 address to score. |
| `billing_email` | string | no | Customer billing email address used as transaction scoring context. |
| `billing_country` | string | no | Customer billing country name or ISO-Alpha2 country code. |
| `billing_phone` | string | no | Customer billing phone number used as transaction scoring context. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native IPQS Fraud and Risk Scoring API returns.

## Native endpoint

Through the native IPQS Fraud and Risk Scoring API, this operation is `GET /ip/{{credentials.apiKey}}/:ip` (base URL `https://www.ipqualityscore.com/api/json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/score-ip-transaction.md) for the provider-specific parameters and requirements.

