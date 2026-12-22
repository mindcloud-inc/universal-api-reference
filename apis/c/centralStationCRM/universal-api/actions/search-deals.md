# CentralStationCRM: Search Deals

Finds deals in CentralStationCRM by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/search-deals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CentralStationCRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/search-deals/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/search-deals/run', {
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
      "companyId": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "currentState": "string",
      "dealTypeId": 1,
      "dealTypeStageId": 1,
      "description": "string",
      "finishedAt": "2026-05-07T12:00:00.000Z",
      "groupId": 1,
      "id": 1,
      "name": "Ava Chen",
      "previousDealId": 1,
      "probability": 1,
      "targetDate": "2026-05-07T12:00:00.000Z",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "updatedByUserId": 1,
      "userId": 1,
      "value": "string",
      "valueCount": "string",
      "valueSum": "string",
      "valueType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | number |  |
| `companyId` | number |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `currentState` | string |  |
| `dealTypeId` | number |  |
| `dealTypeStageId` | number |  |
| `description` | string |  |
| `finishedAt` | date |  |
| `groupId` | number |  |
| `id` | number |  |
| `name` | string |  |
| `previousDealId` | number |  |
| `probability` | number |  |
| `targetDate` | date |  |
| `updatedAt` | date |  |
| `updatedByUserId` | number |  |
| `userId` | number |  |
| `value` | string |  |
| `valueCount` | string |  |
| `valueSum` | string |  |
| `valueType` | string |  |

## Native endpoint

Through the native CentralStationCRM API, this operation is `GET /api/deals/search` (base URL `https://api.centralstationcrm.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-deals.md) for the provider-specific parameters and requirements.

