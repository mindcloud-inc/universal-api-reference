# Instapaper: Reorder Folders



```
POST https://connect.mindcloud.co/v2/universal/apps/instapaper/actions/reorder-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Instapaper `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instapaper/actions/reorder-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "order": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instapaper/actions/reorder-folders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "order": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `order` | string | yes | Comma-separated folder_id:position pairs including every folder you want ordered. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folderId": 1,
      "title": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folderId` | number |  |
| `title` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Instapaper API, this operation is `POST /api/1/folders/set_order` (base URL `https://www.instapaper.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/reorder-folders.md) for the provider-specific parameters and requirements.

