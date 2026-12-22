# Tophhie Cloud: Get PDS Uptime Stats

Retrieves PDS uptime statistics from Tophhie Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-pds-uptime-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tophhie Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-pds-uptime-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/get-pds-uptime-stats/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | date | no | Optional start date for uptime statistics. |
| `endDate` | date | no | Optional end date for uptime statistics. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availability": 1,
      "average_incident": 1,
      "longest_incident": 1,
      "number_of_incidents": 1,
      "total_downtime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availability` | number | Availability percentage. |
| `average_incident` | number | Average incident duration. |
| `longest_incident` | number | Longest incident duration. |
| `number_of_incidents` | number | Number of incidents. |
| `total_downtime` | number | Total downtime. |

## Native endpoint

Through the native Tophhie Cloud API, this operation is `GET /pds/uptimeStats` (base URL `https://api.tophhie.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-pds-uptime-stats.md) for the provider-specific parameters and requirements.

