# Kite Suite: Undo Whiteboard Object Deletion



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/undo-whiteboard-object-deletion/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/undo-whiteboard-object-deletion/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "_id": "string",
    "body": {},
    "nodes[]": [
      "string"
    ],
    "index": 1,
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/undo-whiteboard-object-deletion/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "_id": "string",
      "body": {},
      "nodes[]": ["string"],
      "index": 1,
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `_id` | string | yes | ID of the object to restore. |
| `body` | object | yes | Request body |
| `nodes[]` | array | yes | Array of node objects to restore. |
| `index` | number | yes | Position of the restored object in the whiteboard's object list. |
| `type` | string | yes | Type of object being restored. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | object | Restored whiteboard object. |

## Native endpoint

Through the native Kite Suite API, this operation is `PATCH /api/v1/white-board/object/undo-redo` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/undo-whiteboard-object-deletion.md) for the provider-specific parameters and requirements.

