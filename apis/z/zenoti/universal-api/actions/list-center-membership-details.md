# Zenoti: List Center Membership Details



```
POST https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-center-membership-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenoti `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-center-membership-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenoti/actions/list-center-membership-details/run', {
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
| `centerId` | list | no |  |
| `status` | list | no |  |
| `createdDate` | date | no |  |
| `lastUpdatedDate` | date | no |  |
| `returnOnlyTotal` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelledDate": "2026-05-07T12:00:00.000Z",
      "closedDate": "2026-05-07T12:00:00.000Z",
      "creditsAmount": 1,
      "endDate": "2026-05-07T12:00:00.000Z",
      "freezeDate": "2026-05-07T12:00:00.000Z",
      "guest": {
        "code": "string",
        "id": "string",
        "name": "Ava Chen"
      },
      "id": "string",
      "membership": {
        "code": "string",
        "id": "string",
        "name": "Ava Chen",
        "type": "string",
        "versionId": "string"
      },
      "productsAmount": 1,
      "recurrenceStatus": "string",
      "renewalDetails": "string",
      "servicesAmount": 1,
      "soldDate": "2026-05-07T12:00:00.000Z",
      "startDate": "2026-05-07T12:00:00.000Z",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelledDate` | date |  |
| `closedDate` | date |  |
| `creditsAmount` | number |  |
| `endDate` | date |  |
| `freezeDate` | date |  |
| `guest.code` | string |  |
| `guest.id` | string |  |
| `guest.name` | string |  |
| `id` | string |  |
| `membership.code` | string |  |
| `membership.id` | string |  |
| `membership.name` | string |  |
| `membership.type` | string |  |
| `membership.versionId` | string |  |
| `productsAmount` | number |  |
| `recurrenceStatus` | string |  |
| `renewalDetails` | string |  |
| `servicesAmount` | number |  |
| `soldDate` | date |  |
| `startDate` | date |  |
| `status` | string |  |

## Native endpoint

Through the native Zenoti API, this operation is `GET centers/:centerId/members` (base URL `https://api.zenoti.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-center-membership-details.md) for the provider-specific parameters and requirements.

