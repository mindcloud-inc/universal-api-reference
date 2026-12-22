# Metance: Get Content By ID

Retrieves content from Metance by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-content-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metance `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-content-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metance/actions/get-content-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Metance content identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answerCount": 1,
      "contentText": "string",
      "contentUrl": "https://example.com",
      "folderName": "Ava Chen",
      "id": 1,
      "name": "Ava Chen",
      "status": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answerCount` | number | Answer count |
| `contentText` | string | Content text |
| `contentUrl` | string | Content URL slug |
| `folderName` | string | Folder name |
| `id` | number | Content ID |
| `name` | string | Content name |
| `status` | number | Content status |
| `title` | string | Content title |

## Native endpoint

Through the native Metance API, this operation is `GET /contents/{id}` (base URL `https://api.metance.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-content-by-id.md) for the provider-specific parameters and requirements.

