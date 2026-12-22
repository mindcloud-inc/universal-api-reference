# Uploadcare: Get Group

Retrieves a group record from Uploadcare.

```
POST https://connect.mindcloud.co/v2/universal/apps/uploadcare/actions/get-group/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uploadcare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uploadcare/actions/get-group/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uploadcare/actions/get-group/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `uuid` | string | yes | Uploadcare group UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cdnUrl": "https://example.com",
      "datetimeCreated": "2026-05-07T12:00:00.000Z",
      "files": [
        {}
      ],
      "filesCount": 1,
      "id": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cdnUrl` | string | CDN URL for the group. |
| `datetimeCreated` | date | Timestamp when the group was created. |
| `files` | array<object> | Files currently contained in the group. |
| `filesCount` | number | Number of files in the group. |
| `id` | string | Uploadcare group identifier. |
| `url` | string | REST API URL for the group. |

## Native endpoint

Through the native Uploadcare API, this operation is `GET /groups/:uuid/` (base URL `https://api.uploadcare.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-group.md) for the provider-specific parameters and requirements.

