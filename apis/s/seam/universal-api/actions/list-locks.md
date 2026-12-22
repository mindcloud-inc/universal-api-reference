# Seam: List Locks

Retrieves a list of locks from Seam.

```
POST https://connect.mindcloud.co/v2/universal/apps/seam/actions/list-locks/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Seam `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/seam/actions/list-locks/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/seam/actions/list-locks/run', {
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
| `connectedAccountId` | string | no | ID of the connected account for which you want to list locks. |
| `search` | string | no | Search string for locks. |
| `spaceId` | string | no | ID of the space for which you want to list locks. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canProgramOnlineAccessCodes": true,
      "canRemotelyUnlock": true,
      "canUnlockWithCode": true,
      "capabilitiesSupported": [
        "string"
      ],
      "connectedAccountId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "customMetadata": {},
      "deviceId": "string",
      "deviceManufacturer": {},
      "deviceProvider": {},
      "deviceType": "string",
      "displayName": "Ava Chen",
      "errors": [
        {}
      ],
      "isManaged": true,
      "location": {},
      "nickname": "Ava Chen",
      "properties": {},
      "spaceIds": [
        "string"
      ],
      "warnings": [
        {}
      ],
      "workspaceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canProgramOnlineAccessCodes` | boolean |  |
| `canRemotelyUnlock` | boolean |  |
| `canUnlockWithCode` | boolean |  |
| `capabilitiesSupported` | array<string> |  |
| `connectedAccountId` | string |  |
| `createdAt` | date |  |
| `customMetadata` | object |  |
| `deviceId` | string |  |
| `deviceManufacturer` | object |  |
| `deviceProvider` | object |  |
| `deviceType` | string |  |
| `displayName` | string |  |
| `errors` | array<object> |  |
| `isManaged` | boolean |  |
| `location` | object |  |
| `nickname` | string |  |
| `properties` | object |  |
| `spaceIds` | array<string> |  |
| `warnings` | array<object> |  |
| `workspaceId` | string |  |

## Native endpoint

Through the native Seam API, this operation is `POST /locks/list` (base URL `https://connect.getseam.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-locks.md) for the provider-specific parameters and requirements.

