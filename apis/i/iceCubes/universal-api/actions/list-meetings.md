# IceCubes: List Meetings



```
POST https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/list-meetings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IceCubes `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/list-meetings/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iceCubes/actions/list-meetings/run', {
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
| `keyword` | string | no | Search by meeting title or keyword. |
| `participant` | string | no | Filter by participant email address. |
| `fromDate` | date | no | Filter meetings from this date forward. |
| `toDate` | date | no | Filter meetings up to this date. |
| `scope` | list | no | Limit results to your personal meetings or the organization scope. One of: `0`, `1`. |
| `tag` | string | no | Filter by tag name. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `hubspotDealId` | string | no | Filter by HubSpot deal ID. |
| `salesforceOpportunityId` | string | no | Filter by Salesforce opportunity ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "meetings": [
        {}
      ],
      "pagination": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `meetings` | array<object> | List of meetings. |
| `pagination` | object | Pagination metadata for the meeting list. |

## Native endpoint

Through the native IceCubes API, this operation is `GET /meetings` (base URL `https://icecubes.app/api/public`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-meetings.md) for the provider-specific parameters and requirements.

