# Zenkit: Delete Deprecated Entry

Deletes a deprecated item from Zenkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/zenkit/actions/delete-deprecated-entry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zenkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zenkit/actions/delete-deprecated-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entryAllId": "string",
    "listAllId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zenkit/actions/delete-deprecated-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entryAllId": "string",
      "listAllId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `entryAllId` | string | yes | The entry all id |
| `listAllId` | string | yes | The list all id |

## Response

```json
{
  "success": true,
  "data": [
    {
      "entry": {
        "id": 1,
        "listId": 1,
        "shortId": "string",
        "uuid": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `entry.id` | number |  |
| `entry.listId` | number |  |
| `entry.shortId` | string |  |
| `entry.uuid` | string |  |

## Native endpoint

Through the native Zenkit API, this operation is `DELETE /lists/:listAllId/deprecated-entries/:entryAllId` (base URL `https://zenkit.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-deprecated-entry.md) for the provider-specific parameters and requirements.

