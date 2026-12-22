# QuintaDB: Remove File

Removes a file from a QuintaDB record.

```
POST https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/remove-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuintaDB `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/remove-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "app_id": "string",
    "dtype_id": "string",
    "property_id": "string",
    "single_file_name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quintaDB/actions/remove-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "app_id": "string",
      "dtype_id": "string",
      "property_id": "string",
      "single_file_name": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `app_id` | string | yes |  |
| `dtype_id` | string | yes |  |
| `property_id` | string | yes |  |
| `single_file_name` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string | QuintaDB file-removal message. |

## Native endpoint

Through the native QuintaDB API, this operation is `GET /dtypes/delete_dtype_file/:app_id/:dtype_id/:property_id.json` (base URL `https://quintadb.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-file.md) for the provider-specific parameters and requirements.

