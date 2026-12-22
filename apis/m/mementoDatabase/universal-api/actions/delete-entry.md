# Memento Database: Delete Entry

Deletes an existing entry from a Memento Database library.

```
POST https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/delete-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Memento Database `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/delete-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "libraryId": "string",
    "entryId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mementoDatabase/actions/delete-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "libraryId": "string",
      "entryId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `libraryId` | string | yes | The ID of the library. |
| `entryId` | string | yes | The ID of the entry. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "statusCode": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `statusCode` | number |  |
| `success` | boolean |  |

## Native endpoint

Through the native Memento Database API, this operation is `DELETE /libraries/[:libraryId]/entries/[:entryId]` (base URL `https://api.mementodatabase.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-entry.md) for the provider-specific parameters and requirements.

