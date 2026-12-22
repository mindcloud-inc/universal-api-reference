# DitLead: Delete List



```
POST https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/delete-list/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DitLead `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/delete-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ditLead/actions/delete-list/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | yes | Public ID of the list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "deletedList": {
          "listName": "Ava Chen",
          "publicId": "string"
        },
        "message": "string"
      },
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.deletedList.listName` | string |  |
| `data.deletedList.publicId` | string |  |
| `data.message` | string |  |
| `success` | boolean |  |

## Native endpoint

Through the native DitLead API, this operation is `DELETE /v1/list/{listId}` (base URL `https://api.ditlead.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-list.md) for the provider-specific parameters and requirements.

