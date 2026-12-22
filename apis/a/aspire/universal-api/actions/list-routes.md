# Aspire: List Routes



```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-routes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-routes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-routes/run', {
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
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "allowEquipmentTimeReporting": true,
      "branchID": 1,
      "branchName": "Ava Chen",
      "color": "string",
      "crewLeaderContactID": 1,
      "crewLeaderContactName": "Ava Chen",
      "displayOrder": 1,
      "divisionID": 1,
      "divisionName": "Ava Chen",
      "equipmentID": {},
      "equipmentName": {},
      "hours": 1,
      "managerContactID": 1,
      "managerName": "Ava Chen",
      "percentTravelTime": 1,
      "routeID": 1,
      "routeName": "Ava Chen",
      "routeSize": 1,
      "showDailyPlan": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `allowEquipmentTimeReporting` | boolean |  |
| `branchID` | number |  |
| `branchName` | string |  |
| `color` | string |  |
| `crewLeaderContactID` | number |  |
| `crewLeaderContactName` | string |  |
| `displayOrder` | number |  |
| `divisionID` | number |  |
| `divisionName` | string |  |
| `equipmentID` | object |  |
| `equipmentName` | object |  |
| `hours` | number |  |
| `managerContactID` | number |  |
| `managerName` | string |  |
| `percentTravelTime` | number |  |
| `routeID` | number |  |
| `routeName` | string |  |
| `routeSize` | number |  |
| `showDailyPlan` | boolean |  |

## Native endpoint

Through the native Aspire API, this operation is `GET Routes` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-routes.md) for the provider-specific parameters and requirements.

