# Raisely: List Donations

Retrieves donations from Raisely.

```
POST https://connect.mindcloud.co/v2/universal/apps/raisely/actions/list-donations/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raisely `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raisely/actions/list-donations/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raisely/actions/list-donations/run', {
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
| `private` | boolean | no | Returns the full record when authenticated |
| `q` | string | no | Search query to find records matching |
| `type` | string | no | Filter Donation based on their type value |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `currency` | string | no | Filter Donation based on their currency value |
| `isSuspicious` | boolean | no | Filter Donation based on their isSuspicious value |
| `status` | string | no | Filter Donation based on their status value |
| `mode` | string | no | Filter Donation based on their mode value |
| `user` | string | no | Filter by user uuid |
| `campaign` | string | no | Filter by campaign path or uuid |
| `organisation` | string | no | Filter by organisation uuid |
| `profile` | string | no | Filter by profile path or uuid |
| `subscription` | string | no | Filter by subscription uuid |
| `matchedDonationConfig` | string | no | Filter by matched donation config path or uuid |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "anonymous": true,
      "campaignUuid": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "email": "ava@example.com",
      "fee": 1,
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "id": 1,
      "lastName": "Chen",
      "message": "string",
      "method": "string",
      "mode": "string",
      "preferredName": "Ava Chen",
      "profileUuid": "string",
      "publicAmount": 1,
      "publicFee": 1,
      "status": "string",
      "subscriptionUuid": "string",
      "total": 1,
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "userUuid": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `anonymous` | boolean |  |
| `campaignUuid` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `email` | string |  |
| `fee` | number |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `id` | number |  |
| `lastName` | string |  |
| `message` | string |  |
| `method` | string |  |
| `mode` | string |  |
| `preferredName` | string |  |
| `profileUuid` | string |  |
| `publicAmount` | number |  |
| `publicFee` | number |  |
| `status` | string |  |
| `subscriptionUuid` | string |  |
| `total` | number |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `userUuid` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Raisely API, this operation is `GET /donations` (base URL `https://api.raisely.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-donations.md) for the provider-specific parameters and requirements.

