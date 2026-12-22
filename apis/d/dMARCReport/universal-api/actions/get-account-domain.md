# DMARC Report: Get Account Domain

Retrieves a domain account from DMARC Report.

```
POST https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-account-domain/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DMARC Report `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-account-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dMARCReport/actions/get-account-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | yes | DMARC Report account identifier from the endpoint path. |
| `id` | string | yes | Account domain identifier from the endpoint path. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "domainId": 1,
      "id": 1,
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number | Account identifier on the account-domain record. |
| `domainId` | number | Domain identifier on the account-domain record. |
| `id` | number | Account-domain record identifier. |
| `timestamp` | string | Timestamp returned by DMARC Report for the account-domain record. |

## Native endpoint

Through the native DMARC Report API, this operation is `GET /accounts/:accountId/domain_accounts/:id` (base URL `https://api.dmarcreport.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-account-domain.md) for the provider-specific parameters and requirements.

