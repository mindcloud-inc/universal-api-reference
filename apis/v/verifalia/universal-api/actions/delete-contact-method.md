# Verifalia: Delete Contact Method

Deletes an existing contact method from Verifalia.

```
POST https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/delete-contact-method/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Verifalia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/delete-contact-method/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string",
    "contactMethodId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/verifalia/actions/delete-contact-method/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string",
      "contactMethodId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | string | yes | The Verifalia user ID. |
| `contactMethodId` | string | yes | The Verifalia contact method ID. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Verifalia API returns.

## Native endpoint

Through the native Verifalia API, this operation is `DELETE /users/{user-id}/contact-methods/{contact-method-id}` (base URL `https://api-1.verifalia.com/v2.7`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-contact-method.md) for the provider-specific parameters and requirements.

