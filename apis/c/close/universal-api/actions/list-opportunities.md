# Close: List Opportunities

Retrieves opportunities from Close.

```
POST https://connect.mindcloud.co/v2/universal/apps/close/actions/list-opportunities/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Close `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/close/actions/list-opportunities/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/close/actions/list-opportunities/run', {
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
| `leadId` | string | no | Filter by Lead ID. |
| `query` | string | no | Free-text search query. |
| `statusId` | string | no | Filter by opportunity status ID. |
| `statusType` | string | no | Filter by status type. |
| `userId` | string | no | Filter by owner user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "countByValuePeriod": {},
      "data": [
        {}
      ],
      "expectedValueAnnual": 1,
      "expectedValueAnnualFormatted": "string",
      "expectedValueAnnualized": 1,
      "expectedValueAnnualizedFormatted": "string",
      "expectedValueMonthly": 1,
      "expectedValueMonthlyFormatted": "string",
      "expectedValueOneTime": 1,
      "expectedValueOneTimeFormatted": "string",
      "hasMore": true,
      "totalResults": 1,
      "totalValueAnnual": 1,
      "totalValueAnnualFormatted": "string",
      "totalValueAnnualized": 1,
      "totalValueAnnualizedFormatted": "string",
      "totalValueMonthly": 1,
      "totalValueMonthlyFormatted": "string",
      "totalValueOneTime": 1,
      "totalValueOneTimeFormatted": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `countByValuePeriod` | object |  |
| `data` | array<object> |  |
| `expectedValueAnnual` | number |  |
| `expectedValueAnnualFormatted` | string |  |
| `expectedValueAnnualized` | number |  |
| `expectedValueAnnualizedFormatted` | string |  |
| `expectedValueMonthly` | number |  |
| `expectedValueMonthlyFormatted` | string |  |
| `expectedValueOneTime` | number |  |
| `expectedValueOneTimeFormatted` | string |  |
| `hasMore` | boolean |  |
| `totalResults` | number |  |
| `totalValueAnnual` | number |  |
| `totalValueAnnualFormatted` | string |  |
| `totalValueAnnualized` | number |  |
| `totalValueAnnualizedFormatted` | string |  |
| `totalValueMonthly` | number |  |
| `totalValueMonthlyFormatted` | string |  |
| `totalValueOneTime` | number |  |
| `totalValueOneTimeFormatted` | string |  |

## Native endpoint

Through the native Close API, this operation is `GET /opportunity/` (base URL `https://api.close.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-opportunities.md) for the provider-specific parameters and requirements.

