# Environmental Protection Agency: Check API Availability

Retrieves API availability status from EPA AQS.

```
POST https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/check-api-availability/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Environmental Protection Agency `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/check-api-availability/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/environmentalProtectionAgency/actions/check-api-availability/run', {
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
      "request_time": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `request_time` | date | Server timestamp for the request. |
| `status` | string | EPA API availability status from the response header. |
| `url` | string | URL processed by EPA. |

## Native endpoint

Through the native Environmental Protection Agency API, this operation is `GET /metaData/isAvailable` (base URL `https://aqs.epa.gov/data/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-api-availability.md) for the provider-specific parameters and requirements.

