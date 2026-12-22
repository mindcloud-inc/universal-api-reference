# VoilaNorbert: Remove Bulk File

Deletes a bulk file from VoilaNorbert.

```
POST https://connect.mindcloud.co/v2/universal/apps/voilaNorbert/actions/remove-bulk-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VoilaNorbert `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/voilaNorbert/actions/remove-bulk-file/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/voilaNorbert/actions/remove-bulk-file/run', {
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
| `id` | number | yes | The bulk file id to remove. |
| `recursive` | boolean | no | When true, remove related lists and contacts too. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "recursive": true,
      "result": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `recursive` | boolean |  |
| `result` | string |  |

## Native endpoint

Through the native VoilaNorbert API, this operation is `DELETE /massives/:id` (base URL `https://api.voilanorbert.com/2018-01-08`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-bulk-file.md) for the provider-specific parameters and requirements.

