# Maildroppa: Update Subscriber Field



```
POST https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/update-subscriber-field/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Maildroppa `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/update-subscriber-field/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/maildroppa/actions/update-subscriber-field/run', {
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
| `dataType` | string | no | Data type of the field. |
| `id` | string | no | Unique identifier of the field type. |
| `name` | string | no | Display name of the field type. |
| `optionValues[]` | array | no | List of allowable option values if the data type supports choices. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "dataType": "string",
      "id": "string",
      "name": "Ava Chen",
      "optionValues": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `dataType` | string | Data type of the field. |
| `id` | string | Unique identifier of the field type. |
| `name` | string | Display name of the field type. |
| `optionValues` | array<string> | List of allowable option values if the data type supports choices. |

## Native endpoint

Through the native Maildroppa API, this operation is `PUT /field-type` (base URL `https://api.maildroppa.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subscriber-field.md) for the provider-specific parameters and requirements.

