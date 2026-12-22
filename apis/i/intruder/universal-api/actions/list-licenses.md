# Intruder: List Licenses



```
POST https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-licenses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Intruder `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-licenses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intruder/actions/list-licenses/run', {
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
      "availableApplicationLicenses": 1,
      "availableInfrastructureLicenses": 1,
      "consumedApplicationLicenses": 1,
      "consumedInfrastructureLicenses": 1,
      "totalApplicationLicenses": 1,
      "totalInfrastructureLicenses": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableApplicationLicenses` | number |  |
| `availableInfrastructureLicenses` | number |  |
| `consumedApplicationLicenses` | number |  |
| `consumedInfrastructureLicenses` | number |  |
| `totalApplicationLicenses` | number |  |
| `totalInfrastructureLicenses` | number |  |

## Native endpoint

Through the native Intruder API, this operation is `GET /licenses/` (base URL `https://api.intruder.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-licenses.md) for the provider-specific parameters and requirements.

