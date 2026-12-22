# EMnify: Retrieve Endpoint Data Quota Details

Retrieves endpoint data quota details from EMnify.

```
POST https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/retrieve-endpoint-data-quota-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EMnify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/retrieve-endpoint-data-quota-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "authToken": "Paste the auth_token from Retrieve Authentication Token",
    "endpointId": "18811970"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/retrieve-endpoint-data-quota-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "authToken": "Paste the auth_token from Retrieve Authentication Token",
      "endpointId": "18811970"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `authToken` | string | yes | Auth token from Retrieve Authentication Token. Example: `Paste the auth_token from Retrieve Authentication Token`. |
| `endpointId` | number | yes | Endpoint ID to inspect. Example: `18811970`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionOnExhaustion": {
        "description": "string",
        "id": 1
      },
      "autoRefill": 1,
      "expiryDate": "2026-05-07T12:00:00.000Z",
      "lastStatusChangeDate": "2026-05-07T12:00:00.000Z",
      "lastVolumeAdded": 1,
      "peakThroughput": 1,
      "status": {
        "description": "string",
        "id": 1
      },
      "thresholdPercentage": 1,
      "thresholdVolume": 1,
      "volume": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionOnExhaustion.description` | string |  |
| `actionOnExhaustion.id` | number |  |
| `autoRefill` | number |  |
| `expiryDate` | date |  |
| `lastStatusChangeDate` | date |  |
| `lastVolumeAdded` | number |  |
| `peakThroughput` | number |  |
| `status.description` | string |  |
| `status.id` | number |  |
| `thresholdPercentage` | number |  |
| `thresholdVolume` | number |  |
| `volume` | number |  |

## Native endpoint

Through the native EMnify API, this operation is `GET /endpoint/:endpoint_id/quota/data` (base URL `https://cdn.emnify.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-endpoint-data-quota-details.md) for the provider-specific parameters and requirements.

