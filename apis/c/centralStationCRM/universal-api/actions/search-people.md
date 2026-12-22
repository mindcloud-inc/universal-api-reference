# CentralStationCRM: Search People

Finds people in CentralStationCRM by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/search-people/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CentralStationCRM `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/search-people/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/search-people/run', {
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
      "background": "string",
      "countryCode": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdByUserId": 1,
      "firstName": "Ava",
      "gender": "string",
      "genderIdentity": "string",
      "groupId": 1,
      "id": 1,
      "name": "Ava Chen",
      "salutation": "string",
      "title": "string",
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
| `background` | string |  |
| `countryCode` | string |  |
| `createdAt` | date |  |
| `createdByUserId` | number |  |
| `firstName` | string |  |
| `gender` | string |  |
| `genderIdentity` | string |  |
| `groupId` | number |  |
| `id` | number |  |
| `name` | string |  |
| `salutation` | string |  |
| `title` | string |  |
| `updatedAt` | date |  |
| `updatedByUserId` | number |  |
| `userId` | number |  |

## Native endpoint

Through the native CentralStationCRM API, this operation is `GET /api/people/search` (base URL `https://api.centralstationcrm.net`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-people.md) for the provider-specific parameters and requirements.

