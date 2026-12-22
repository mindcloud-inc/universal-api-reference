# Float: List Phases

Retrieves phases from Float.

```
POST https://connect.mindcloud.co/v2/universal/apps/float/actions/list-phases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Float `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/float/actions/list-phases/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/float/actions/list-phases/run', {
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
      "active": 1,
      "budgetTotal": {},
      "color": {},
      "created": "string",
      "defaultHourlyRate": {},
      "endDate": "string",
      "modified": "string",
      "name": "Ava Chen",
      "nonBillable": {},
      "notes": {},
      "phaseId": 1,
      "projectId": 1,
      "startDate": "string",
      "status": 1,
      "tentative": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | number |  |
| `budgetTotal` | object |  |
| `color` | object |  |
| `created` | string |  |
| `defaultHourlyRate` | object |  |
| `endDate` | string |  |
| `modified` | string |  |
| `name` | string |  |
| `nonBillable` | object |  |
| `notes` | object |  |
| `phaseId` | number |  |
| `projectId` | number |  |
| `startDate` | string |  |
| `status` | number |  |
| `tentative` | number |  |

## Native endpoint

Through the native Float API, this operation is `GET /phases` (base URL `https://api.float.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-phases.md) for the provider-specific parameters and requirements.

