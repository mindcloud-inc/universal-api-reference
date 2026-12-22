# EMnify: Get Endpoint Details

Retrieves details for an endpoint from EMnify.

```
POST https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/get-endpoint-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EMnify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/get-endpoint-details/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eMnify/actions/get-endpoint-details/run', {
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
| `endpointId` | number | yes | Endpoint ID to retrieve. Example: `18811970`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "imei": {},
      "imeiLock": true,
      "imeiWithLuhn": {},
      "ipAddress": "string",
      "ipAddressSpace": {
        "id": 1,
        "ipAddressSpace": "string",
        "ipAddressVersion": 1
      },
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "serviceProfile": {
        "id": 1,
        "name": "Ava Chen"
      },
      "status": {
        "description": "string",
        "id": 1
      },
      "tags": {},
      "tariffProfile": {
        "id": 1,
        "name": "Ava Chen",
        "satelliteCapable": true
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | date |  |
| `id` | number |  |
| `imei` | object |  |
| `imeiLock` | boolean |  |
| `imeiWithLuhn` | object |  |
| `ipAddress` | string |  |
| `ipAddressSpace.id` | number |  |
| `ipAddressSpace.ipAddressSpace` | string |  |
| `ipAddressSpace.ipAddressVersion` | number |  |
| `lastUpdated` | date |  |
| `name` | string |  |
| `serviceProfile.id` | number |  |
| `serviceProfile.name` | string |  |
| `status.description` | string |  |
| `status.id` | number |  |
| `tags` | object |  |
| `tariffProfile.id` | number |  |
| `tariffProfile.name` | string |  |
| `tariffProfile.satelliteCapable` | boolean |  |

## Native endpoint

Through the native EMnify API, this operation is `GET /endpoint/:endpoint_id` (base URL `https://cdn.emnify.net/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-endpoint-details.md) for the provider-specific parameters and requirements.

