# Caspio: List File Folders

Retrieves all file folders from Caspio.

```
POST https://connect.mindcloud.co/v2/universal/apps/caspio/actions/list-file-folders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Caspio `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/caspio/actions/list-file-folders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/caspio/actions/list-file-folders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `externalKey` | string | no | Optional parent folder ID. |
| `pageNumber` | number | no | Page number. |
| `pageSize` | number | no | Rows per page. |
| `sortField` | string | no | Sort field. |
| `sortDescending` | boolean | no | Set true for descending order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "Pagination": {},
      "Result": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `Pagination` | object |  |
| `Result` | array<object> |  |

## Native endpoint

Through the native Caspio API, this operation is `GET /v3/files/folders` (base URL `https://d2hbw900.caspio.com/integrations/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-file-folders.md) for the provider-specific parameters and requirements.

