# Eventbrite: Get Organization Sales Report

Retrieves an organization sales report from Eventbrite.

```
POST https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/get-organization-sales-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eventbrite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/get-organization-sales-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "endDate": "string",
    "eventIds": "string",
    "organizationId": "string",
    "startDate": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eventbrite/actions/get-organization-sales-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "endDate": "string",
      "eventIds": "string",
      "organizationId": "string",
      "startDate": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `endDate` | string | yes | End datetime in UTC ISO format. |
| `eventIds` | string | yes | One or more Eventbrite event IDs. |
| `organizationId` | string | yes | Organization identifier. |
| `startDate` | string | yes | Start datetime in UTC ISO format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "date": "string",
          "dateLocalized": "string",
          "totals": {
            "currency": "string",
            "fees": "string",
            "gross": "string",
            "net": "string",
            "quantity": 1
          }
        }
      ],
      "eventIds": [
        "string"
      ],
      "timezone": "string",
      "totals": {
        "currency": "string",
        "fees": "string",
        "gross": "string",
        "net": "string",
        "quantity": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].date` | string |  |
| `data[].dateLocalized` | string |  |
| `data[].totals.currency` | string |  |
| `data[].totals.fees` | string |  |
| `data[].totals.gross` | string |  |
| `data[].totals.net` | string |  |
| `data[].totals.quantity` | number |  |
| `eventIds[]` | string |  |
| `timezone` | string |  |
| `totals.currency` | string |  |
| `totals.fees` | string |  |
| `totals.gross` | string |  |
| `totals.net` | string |  |
| `totals.quantity` | number |  |

## Native endpoint

Through the native Eventbrite API, this operation is `GET /organizations/:organizationId/reports/sales/` (base URL `https://www.eventbriteapi.com/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-organization-sales-report.md) for the provider-specific parameters and requirements.

