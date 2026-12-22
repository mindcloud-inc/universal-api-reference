# Trackabi: List Leaves

Retrieves company leave records from Trackabi.

```
POST https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-leaves/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Trackabi `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-leaves/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/trackabi/actions/list-leaves/run', {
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
| `startDate` | date | no | The start date for filtering records in YYYY-MM-DD format. |
| `endDate` | date | no | The end date for filtering records in YYYY-MM-DD format. |
| `own` | number | no | Set to 1 to return only leaves belonging to the API key owner. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "": [
        {
          "cancellationReason": "string",
          "endDate": "string",
          "endDateHalfDay": 1,
          "id": 1,
          "memberId": 1,
          "notes": "string",
          "organizationId": 1,
          "rejectionReason": "string",
          "startDate": "string",
          "startDateHalfDay": 1,
          "status": "string",
          "workingDays": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `[].cancellationReason` | string |  |
| `[].endDate` | string |  |
| `[].endDateHalfDay` | number |  |
| `[].id` | number |  |
| `[].memberId` | number |  |
| `[].notes` | string |  |
| `[].organizationId` | number |  |
| `[].rejectionReason` | string |  |
| `[].startDate` | string |  |
| `[].startDateHalfDay` | number |  |
| `[].status` | string |  |
| `[].workingDays` | string |  |

## Native endpoint

Through the native Trackabi API, this operation is `GET /api/v1/leaves` (base URL `https://api.trackabi.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-leaves.md) for the provider-specific parameters and requirements.

