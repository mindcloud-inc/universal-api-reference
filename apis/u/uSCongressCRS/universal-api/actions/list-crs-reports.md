# US Congress CRS: List CRS Reports

Retrieves CRS reports from US Congress CRS.

```
POST https://connect.mindcloud.co/v2/universal/apps/uSCongressCRS/actions/list-crs-reports/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a US Congress CRS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uSCongressCRS/actions/list-crs-reports/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uSCongressCRS/actions/list-crs-reports/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fromDateTime` | date | no | Starting timestamp to filter CRS reports by update date. Use ISO timestamp format such as 2026-01-01T00:00:00Z. |
| `toDateTime` | date | no | Ending timestamp to filter CRS reports by update date. Use ISO timestamp format such as 2026-05-05T00:00:00Z. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CRSReports": [
        {}
      ],
      "pagination": {},
      "request": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CRSReports` | array<object> | CRS report records returned by Congress.gov. |
| `pagination` | object | Pagination metadata including total count and next URL. |
| `request` | object | Request metadata returned by Congress.gov. |

## Native endpoint

Through the native US Congress CRS API, this operation is `GET /crsreport` (base URL `https://api.congress.gov/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-crs-reports.md) for the provider-specific parameters and requirements.

