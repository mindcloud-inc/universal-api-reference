# Cryptlex: Get Activation

Retrieves an activation from Cryptlex.

```
POST https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/get-activation/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cryptlex `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/get-activation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cryptlex/actions/get-activation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier for the activation. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appVersion": "string",
      "container": true,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "hostname": "Ava Chen",
      "id": "string",
      "lastSyncedAt": "2026-05-07T12:00:00.000Z",
      "leaseExpiresAt": "2026-05-07T12:00:00.000Z",
      "licenseId": "string",
      "location": {},
      "metadata": [
        {}
      ],
      "meterAttributes": [
        {}
      ],
      "offline": true,
      "organization": {},
      "os": "string",
      "osVersion": "string",
      "productId": "string",
      "releaseChannel": "string",
      "releasePlatform": "string",
      "releaseVersion": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appVersion` | string |  |
| `container` | boolean |  |
| `createdAt` | date |  |
| `expiresAt` | date |  |
| `hostname` | string |  |
| `id` | string |  |
| `lastSyncedAt` | date |  |
| `leaseExpiresAt` | date |  |
| `licenseId` | string |  |
| `location` | object |  |
| `metadata` | array<object> |  |
| `meterAttributes` | array<object> |  |
| `offline` | boolean |  |
| `organization` | object |  |
| `os` | string |  |
| `osVersion` | string |  |
| `productId` | string |  |
| `releaseChannel` | string |  |
| `releasePlatform` | string |  |
| `releaseVersion` | string |  |
| `updatedAt` | date |  |
| `user` | object |  |

## Native endpoint

Through the native Cryptlex API, this operation is `GET /v3/activations/:id` (base URL `https://api.cryptlex.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-activation.md) for the provider-specific parameters and requirements.

