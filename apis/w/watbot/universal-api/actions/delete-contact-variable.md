# Watbot: Delete Contact Variable

Deletes a contact variable from Watbot.

```
POST https://connect.mindcloud.co/v2/universal/apps/watbot/actions/delete-contact-variable/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Watbot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/watbot/actions/delete-contact-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "contactId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/watbot/actions/delete-contact-variable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "contactId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `contactId` | number | yes | ID контакта. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | no | ID переменной. Обязательно, когда name не передан. |
| `name` | string | no | Имя переменной. Обязательно, когда id не передан. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Watbot API returns.

## Native endpoint

Through the native Watbot API, this operation is `POST /deleteContactVariable` (base URL `https://watbot.ru/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-contact-variable.md) for the provider-specific parameters and requirements.

