# Smoove: Check Contact Exists

Checks whether a contact exists in Smoove.

```
POST https://connect.mindcloud.co/v2/universal/apps/smoove/actions/check-contact-exists/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smoove `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smoove/actions/check-contact-exists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "by": "ContactId"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smoove/actions/check-contact-exists/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "by": "ContactId"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |
| `by` | list | yes | One of: `CellPhone`, `ContactId`, `Email`, `ExternalId`. Default: `ContactId`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "value": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `value` | boolean |  |

## Native endpoint

Through the native Smoove API, this operation is `GET /v1/Contacts/:id/Exists` (base URL `https://rest.smoove.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-contact-exists.md) for the provider-specific parameters and requirements.

