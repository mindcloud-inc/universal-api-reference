# DMARC Report: Get Postmaster Account Record

Retrieves a postmaster account record from DMARC Report.

```
POST https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-postmaster-account-record/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DMARC Report `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-postmaster-account-record/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "email": "ava@example.com",
    "item": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-postmaster-account-record/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "email": "ava@example.com",
      "item": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Postmaster account record identifier from the endpoint path. |
| `email` | string | yes | Email address of the connected Postmaster account. |
| `item` | string | yes | Domain for which Postmaster data is needed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "authenticationData": {},
      "deliveryErrorsData": {},
      "domainReputationData": {},
      "encryptionData": {},
      "feedbackLoopData": {},
      "ipReputationData": {},
      "spamRateData": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `authenticationData` | object | Authentication performance keyed by date. |
| `deliveryErrorsData` | object | Delivery error records keyed by date. |
| `domainReputationData` | object | Domain reputation data keyed by date. |
| `encryptionData` | object | Encryption metrics keyed by date. |
| `feedbackLoopData` | object | Feedback loop records keyed by date. |
| `ipReputationData` | object | IP reputation data keyed by date and reputation tier. |
| `spamRateData` | object | Spam rate data keyed by date. |

## Native endpoint

Through the native DMARC Report API, this operation is `GET /postmaster_account_records/:id.json` (base URL `https://api.dmarcreport.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-postmaster-account-record.md) for the provider-specific parameters and requirements.

