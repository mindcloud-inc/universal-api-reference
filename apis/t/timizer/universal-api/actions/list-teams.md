# Timizer: List Teams

Retrieves teams from Timizer.

```
POST https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Timizer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timizer/actions/list-teams/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "activityReportCustomText": "string",
      "allowActivityReportDocuments": true,
      "allowAdminsToCreateActivityReports": true,
      "allowExpenseReports": true,
      "allowHoursActivityReports": true,
      "allowNonSignedActivityReportSharing": true,
      "allowQuarterActivityReports": true,
      "areMembersRestrictedToTeamOnly": true,
      "billingType": "string",
      "brandingLogoAvailable": true,
      "brandingLogoDarkUrl": "https://example.com",
      "brandingLogoEnabled": true,
      "brandingLogoLightUrl": "https://example.com",
      "color": "string",
      "defaultClient": {},
      "defaultContracted": {},
      "forceDefaultContracted": true,
      "id": 1,
      "isActive": true,
      "logoUrl": "https://example.com",
      "name": "Ava Chen",
      "owner": {},
      "restrictActivityReportShareToLastXDays": 1,
      "totalSeatCount": 1,
      "type": "string",
      "usedSeatCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activityReportCustomText` | string |  |
| `allowActivityReportDocuments` | boolean |  |
| `allowAdminsToCreateActivityReports` | boolean |  |
| `allowExpenseReports` | boolean |  |
| `allowHoursActivityReports` | boolean |  |
| `allowNonSignedActivityReportSharing` | boolean |  |
| `allowQuarterActivityReports` | boolean |  |
| `areMembersRestrictedToTeamOnly` | boolean |  |
| `billingType` | string |  |
| `brandingLogoAvailable` | boolean |  |
| `brandingLogoDarkUrl` | string |  |
| `brandingLogoEnabled` | boolean |  |
| `brandingLogoLightUrl` | string |  |
| `color` | string |  |
| `defaultClient` | object |  |
| `defaultContracted` | object |  |
| `forceDefaultContracted` | boolean |  |
| `id` | number |  |
| `isActive` | boolean |  |
| `logoUrl` | string |  |
| `name` | string |  |
| `owner` | object |  |
| `restrictActivityReportShareToLastXDays` | number |  |
| `totalSeatCount` | number |  |
| `type` | string |  |
| `usedSeatCount` | number |  |

## Native endpoint

Through the native Timizer API, this operation is `GET /app/admin-teams` (base URL `https://api.timizer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-teams.md) for the provider-specific parameters and requirements.

