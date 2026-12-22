# Maildroppa: Upsert Subscriber Field By Email



```
POST https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/upsert-subscriber-field-by-email/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildroppa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/upsert-subscriber-field-by-email/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/upsert-subscriber-field-by-email/run', {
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
| `email` | string | no | Email address of the subscriber. |
| `fieldTypeId` | string | no | Unique identifier of the field type. |
| `value` | string | no | New or updated value for the specified subscriber field. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "email": "ava@example.com",
      "fieldTypeId": "string",
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email` | string | Email address of the subscriber. |
| `fieldTypeId` | string | Unique identifier of the field type. |
| `value` | string | New or updated value for the specified subscriber field. |

## Native endpoint

Through the native Maildroppa API, this operation is `POST /subscribers/fields/by-email` (base URL `https://api.maildroppa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/upsert-subscriber-field-by-email.md) for the provider-specific parameters and requirements.

