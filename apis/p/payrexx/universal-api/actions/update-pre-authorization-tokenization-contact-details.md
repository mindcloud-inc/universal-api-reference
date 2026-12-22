# Payrexx: Update Pre-Authorization Tokenization Contact Details

Updates pre-authorization or tokenization contact details in Payrexx.

```
POST https://connect.mindcloud.co/v2/universal/apps/payrexx/actions/update-pre-authorization-tokenization-contact-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Payrexx `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/payrexx/actions/update-pre-authorization-tokenization-contact-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "123456",
    "fields": "[object Object]"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/payrexx/actions/update-pre-authorization-tokenization-contact-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "123456",
      "fields": "[object Object]"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the Pre-Authorization / Tokenization. Example: `123456`. |
| `fields` | object | yes | The contact data fields which should be stored. Example: `[object Object]`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Payrexx API returns.

## Native endpoint

Through the native Payrexx API, this operation is `PUT Transaction/:id/` (base URL `https://api.payrexx.com/v1.14/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-pre-authorization-tokenization-contact-details.md) for the provider-specific parameters and requirements.

