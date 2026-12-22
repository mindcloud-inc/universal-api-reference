# CentralStationCRM: List Protocols

Retrieves all available protocols from CentralStationCRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/list-protocols/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CentralStationCRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/list-protocols/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/list-protocols/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": 1,
      "attachmentsCount": 1,
      "badge": "string",
      "commentsCount": 1,
      "companyId": 1,
      "companyIds": [
        1
      ],
      "confidential": true,
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "dataHash": {},
      "dealIds": [
        1
      ],
      "format": "string",
      "id": 1,
      "name": "Ava Chen",
      "occurredAt": "2026-05-07T12:00:00.000Z",
      "personId": 1,
      "personIds": [
        1
      ],
      "projectIds": [
        1
      ],
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedByUserId": 1,
      "userId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `attachmentsCount` | number |  |
| `badge` | string |  |
| `commentsCount` | number |  |
| `companyId` | number |  |
| `companyIds` | array<number> |  |
| `confidential` | boolean |  |
| `content` | string |  |
| `createdAt` | date |  |
| `dataHash` | object |  |
| `dealIds` | array<number> |  |
| `format` | string |  |
| `id` | number |  |
| `name` | string |  |
| `occurredAt` | date |  |
| `personId` | number |  |
| `personIds` | array<number> |  |
| `projectIds` | array<number> |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `updatedByUserId` | number |  |
| `userId` | number |  |

## Native endpoint

Through the native CentralStationCRM API, this operation is `GET /api/protocols` (base URL `https://api.centralstationcrm.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-protocols.md) for the provider-specific parameters and requirements.

