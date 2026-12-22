# IPQS Fraud and Risk Scoring: Get Device Fingerprint Stats

Retrieves device fingerprint statistics from IPQS.

```
POST https://connect.mindcloud.co/v2/universal/apps/iPQSFraudAndRiskScoring/actions/get-device-fingerprint-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IPQS Fraud and Risk Scoring `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPQSFraudAndRiskScoring/actions/get-device-fingerprint-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "key": "string",
    "secret": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPQSFraudAndRiskScoring/actions/get-device-fingerprint-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "key": "string",
      "secret": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `key` | string | yes | Site domain or domain that requested the custom integration. |
| `secret` | string | yes | User secret created during the IPQS custom integration authentication process. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | no | Optional domain to fetch trackers for. |
| `start` | date | no | Optional start date in YYYY-MM-DD format. |
| `stop` | date | no | Optional stop date in YYYY-MM-DD format, no more than 90 days from start. |
| `trackerName` | string | no | Optional exact tracker name to fetch. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native IPQS Fraud and Risk Scoring API returns.

## Native endpoint

Through the native IPQS Fraud and Risk Scoring API, this operation is `POST /webhooks/ExampleIntegration/json/device_tracker_statistics` (base URL `https://www.ipqualityscore.com/api/json`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-device-fingerprint-stats.md) for the provider-specific parameters and requirements.

