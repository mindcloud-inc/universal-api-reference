# FEMA: List NFIP Community Status Book

Retrieves the NFIP Community Status Book from FEMA.

```
POST https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-community-status-book/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FEMA `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-community-status-book/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fEMA/actions/list-nfip-community-status-book/run', {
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
      "classRating": "string",
      "communityIdNumber": "string",
      "communityName": "Ava Chen",
      "county": "string",
      "currentlyEffectiveMapDate": "string",
      "lastRefresh": "2026-05-07T12:00:00.000Z",
      "nonSfhaDiscount": 1,
      "participatingInNFIP": true,
      "regularEmergencyProgramDate": "string",
      "sfhaDiscount": 1,
      "state": "string",
      "tribal": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `classRating` | string |  |
| `communityIdNumber` | string |  |
| `communityName` | string |  |
| `county` | string |  |
| `currentlyEffectiveMapDate` | string |  |
| `lastRefresh` | date |  |
| `nonSfhaDiscount` | number |  |
| `participatingInNFIP` | boolean |  |
| `regularEmergencyProgramDate` | string |  |
| `sfhaDiscount` | number |  |
| `state` | string |  |
| `tribal` | boolean |  |

## Native endpoint

Through the native FEMA API, this operation is `GET /v1/NfipCommunityStatusBook` (base URL `https://www.fema.gov/api/open`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-nfip-community-status-book.md) for the provider-specific parameters and requirements.

