# Kite Suite: Get Directory by Id



```
POST https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-directory-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kite Suite `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-directory-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiteSuiteCustom/actions/get-directory-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Directory ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "domains": [
        "string"
      ],
      "isEnable": true,
      "isTrashed": true,
      "name": "Ava Chen",
      "owner": "string",
      "syncActivity": [
        "string"
      ],
      "token": "string",
      "type": "string",
      "workspace": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | ID of the Directory |
| `domains` | array |  |
| `isEnable` | boolean | sync status of this directory |
| `isTrashed` | boolean | trash status of this directory* |
| `name` | string | name of directory |
| `owner` | string | owner of the this Directory |
| `syncActivity` | array |  |
| `token` | string |  |
| `type` | string |  |
| `workspace` | string | org ID of directory |

## Native endpoint

Through the native Kite Suite API, this operation is `GET /api/v1/directory/:id` (base URL `https://api.kitesuite.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-directory-by-id.md) for the provider-specific parameters and requirements.

