# EasyBroker: Create Contact Request

Creates or updates a property contact request in EasyBroker.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/create-contact-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a EasyBroker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/create-contact-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "propertyId": "string",
    "name": "Ava Chen",
    "message": "string",
    "source": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyBroker/actions/create-contact-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "propertyId": "string",
      "name": "Ava Chen",
      "message": "string",
      "source": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `propertyId` | string | yes | Property ID that received the contact request. |
| `name` | string | yes | Lead full name. |
| `email` | string | no | Lead email address. |
| `phone` | string | no | Lead phone number. |
| `message` | string | yes | Lead message. |
| `source` | string | yes | Contact source label. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native EasyBroker API returns.

## Native endpoint

Through the native EasyBroker API, this operation is `POST /contact_requests` (base URL `https://api.easybroker.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-contact-request.md) for the provider-specific parameters and requirements.

