# ImageKit.io: Delete Multiple Files

Deletes multiple files from the ImageKit.io media library.

```
POST https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/delete-multiple-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ImageKit.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/delete-multiple-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/imageKit/actions/delete-multiple-files/run', {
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
| `fileIds` | list<string> | no | Default: `["6995e3df5c7cd75eb84cddae"]`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "successfullyDeletedFileIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `successfullyDeletedFileIds` | array<string> |  |

## Native endpoint

Through the native ImageKit.io API, this operation is `POST /files/batch/deleteByFileIds` (base URL `https://api.imagekit.io/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-multiple-files.md) for the provider-specific parameters and requirements.

