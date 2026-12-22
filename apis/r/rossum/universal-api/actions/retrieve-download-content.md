# Rossum: Retrieve Download Content

Retrieves a document download archive from Rossum.

```
POST https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-download-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rossum `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-download-content/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rossum/actions/retrieve-download-content/run', {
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
| `documentsDownloadID` | number | yes | ID of the Rossum download whose archive content should be retrieved. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        1
      ],
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<number> | Binary archive bytes returned from Rossum. |
| `type` | string | Raw response wrapper type. |

## Native endpoint

Through the native Rossum API, this operation is `GET /documents/downloads/:documentsDownloadID/content` (base URL `https://mindcloud.rossum.app/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-download-content.md) for the provider-specific parameters and requirements.

