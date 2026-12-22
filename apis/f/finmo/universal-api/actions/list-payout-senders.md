# Finmo: List Payout Senders

Retrieves payout senders from the Finmo platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/finmo/actions/list-payout-senders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finmo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finmo/actions/list-payout-senders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finmo/actions/list-payout-senders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `payoutSenderId` | string | no |  |
| `type` | string | no |  |
| `senderName` | string | no |  |
| `email` | string | no |  |
| `organizationReferenceId` | string | no |  |
| `addressLine1` | string | no |  |
| `addressLine2` | string | no |  |
| `addressCity` | string | no |  |
| `addressState` | string | no |  |
| `addressCountry` | string | no |  |
| `addressZipCode` | string | no |  |
| `phoneNumber` | string | no |  |
| `phoneCountryCode` | string | no |  |
| `phoneNumberE164` | string | no |  |
| `description` | string | no |  |
| `isActive` | boolean | no |  |
| `createdAt` | string | no |  |
| `limit` | number | no |  |
| `page` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "company": {},
      "createdAt": "string",
      "currency": "string",
      "description": "string",
      "individual": {},
      "isActive": true,
      "metadata": {},
      "orgId": "string",
      "payoutSenderId": "string",
      "senderName": "Ava Chen",
      "type": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `company` | object |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `description` | string |  |
| `individual` | object |  |
| `isActive` | boolean |  |
| `metadata` | object |  |
| `orgId` | string |  |
| `payoutSenderId` | string |  |
| `senderName` | string |  |
| `type` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Finmo API, this operation is `GET /payout-sender` (base URL `https://api.finmo.net/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-payout-senders.md) for the provider-specific parameters and requirements.

