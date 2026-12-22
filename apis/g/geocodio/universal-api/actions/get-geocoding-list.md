# Geocodio: Get Geocoding List

Retrieves geocoding list status from Geocodio.

```
POST https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/get-geocoding-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geocodio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/get-geocoding-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "42"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geocodio/actions/get-geocoding-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "42"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Geocodio list ID. Example: `42`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "downloadUrl": "https://example.com",
      "expiresAt": "2026-05-07T12:00:00.000Z",
      "fields": [
        "string"
      ],
      "file": {
        "estimatedRowsCount": 1,
        "filename": "Ava Chen"
      },
      "id": 1,
      "status": {
        "message": "string",
        "progress": 1,
        "state": "string",
        "timeLeftDescription": "string",
        "timeLeftSeconds": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `downloadUrl` | string | Download URL when available. |
| `expiresAt` | date | Result expiration time. |
| `fields` | array<string> | Requested data append fields. |
| `file.estimatedRowsCount` | number | Estimated number of rows. |
| `file.filename` | string | Uploaded filename. |
| `id` | number | List ID. |
| `status.message` | string | Status message. |
| `status.progress` | number | Processing progress percentage. |
| `status.state` | string | Processing state. |
| `status.timeLeftDescription` | string | Estimated time remaining. |
| `status.timeLeftSeconds` | number | Estimated seconds remaining. |

## Native endpoint

Through the native Geocodio API, this operation is `GET /lists/{id}` (base URL `https://api.geocod.io/v1.12`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-geocoding-list.md) for the provider-specific parameters and requirements.

