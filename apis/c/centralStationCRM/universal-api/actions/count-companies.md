# CentralStationCRM: Count Companies

Retrieves the companies count from CentralStationCRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/count-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CentralStationCRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/count-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/centralStationCRM/actions/count-companies/run', {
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
      "totalEntries": 1,
      "totalSize": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `totalEntries` | number |  |
| `totalSize` | number |  |

## Native endpoint

Through the native CentralStationCRM API, this operation is `GET /api/companies/count` (base URL `https://api.centralstationcrm.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/count-companies.md) for the provider-specific parameters and requirements.

