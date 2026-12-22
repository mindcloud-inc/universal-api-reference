# Rossum: Retrieve Download

Retrieves a document download from Rossum.

```
POST https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-download/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rossum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-download/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "documentsDownloadID": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-download/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "documentsDownloadID": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `documentsDownloadID` | number | yes | ID of the Rossum download to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "expires_at": "2026-05-07T12:00:00.000Z",
      "file_name": "Ava Chen",
      "id": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Download content URL. |
| `expires_at` | date | Download expiration timestamp. |
| `file_name` | string | Generated archive filename. |
| `id` | number | Rossum download ID. |
| `url` | string | Download resource URL. |

## Native endpoint

Through the native Rossum API, this operation is `GET /documents/downloads/:documentsDownloadID` (base URL `https://mindcloud.rossum.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-download.md) for the provider-specific parameters and requirements.

