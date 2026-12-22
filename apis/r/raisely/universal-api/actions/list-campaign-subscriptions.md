# Raisely: List Campaign Subscriptions

Retrieves subscriptions from a Raisely campaign.

```
POST https://connect.mindcloud.co/v2/universal/apps/raisely/actions/list-campaign-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Raisely `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/raisely/actions/list-campaign-subscriptions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "campaign": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/raisely/actions/list-campaign-subscriptions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "campaign": "string"
    },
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
| `campaign` | string | yes | The `uuid`, `path` or domain of the campaign to associate with the request |
| `private` | boolean | no | Returns the full record when authenticated |
| `q` | string | no | Search query to find records matching |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mode` | string | no | Filter Subscription based on their mode value |
| `status` | string | no | Filter Subscription based on their status value |
| `source` | string | no | Filter subscriptions based on their source value of "OFFLINE" or "ONLINE" |
| `userUuid` | string | no | Filter Subscription based on their userUuid value |
| `organisation` | string | no | Filter by organisation uuid |
| `profile` | string | no | Filter by profile path or uuid |
| `user` | string | no | Filter by user uuid |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "campaignUuid": "string",
      "count": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "email": "ava@example.com",
      "failed": true,
      "firstName": "Ava",
      "fullName": "Ava Chen",
      "interval": "string",
      "lastName": "Chen",
      "method": "string",
      "mode": "string",
      "nextPayment": "2026-05-07T12:00:00.000Z",
      "profileUuid": "string",
      "source": "string",
      "status": "string",
      "total": 1,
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
| `campaignUuid` | string |  |
| `count` | number |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `email` | string |  |
| `failed` | boolean |  |
| `firstName` | string |  |
| `fullName` | string |  |
| `interval` | string |  |
| `lastName` | string |  |
| `method` | string |  |
| `mode` | string |  |
| `nextPayment` | date |  |
| `profileUuid` | string |  |
| `source` | string |  |
| `status` | string |  |
| `total` | number |  |
| `updatedAt` | date |  |
| `userUuid` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Raisely API, this operation is `GET /campaigns/:campaign/subscriptions` (base URL `https://api.raisely.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-campaign-subscriptions.md) for the provider-specific parameters and requirements.

