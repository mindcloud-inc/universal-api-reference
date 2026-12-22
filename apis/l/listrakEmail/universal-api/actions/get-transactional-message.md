# Listrak Email: Get Transactional Message



```
POST https://connect.mindcloud.co/v2/universal/apps/listrakEmail/actions/get-transactional-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Listrak Email `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/listrakEmail/actions/get-transactional-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "listID": "string",
    "messageID": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/listrakEmail/actions/get-transactional-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "listID": "string",
      "messageID": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listID` | string | yes |  |
| `messageID` | string | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Listrak Email API returns.

## Native endpoint

Through the native Listrak Email API, this operation is `GET /v1/List/:listID/TransactionalMessage/:messageID` (base URL `https://api.listrak.com/email`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-transactional-message.md) for the provider-specific parameters and requirements.

